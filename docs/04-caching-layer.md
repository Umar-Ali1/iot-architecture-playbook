# 04 — Caching Layer

## The Problem This Solved

The legacy dashboard loaded in 18–22 seconds. Every page load triggered 6–8 ClickHouse queries. Most of those queries were identical across users — every analyst looking at the same rack saw the same 1-hour candle data. The database was doing the same work thousands of times per hour.

The constraint: we couldn't change the data model or rewrite the queries. The optimisation had to sit entirely in the application layer.

Result: dashboard load time dropped from 18–22 seconds to under 1 second. The database query rate dropped by 94%.

---

## Two-Tier Redis Architecture

```mermaid
graph TD
    A[API Request\n GET /candles/?asset=X&interval=1h] --> B{L1 cache check\nRedis db=0}
    B -->|HIT ~80% of requests| C[Return immediately\n< 10ms]
    B -->|MISS| D{L2 cache check\nRedis db=1}
    D -->|HIT ~14% of requests| E[Populate L1\nReturn < 25ms]
    D -->|MISS ~6% of requests| F[ClickHouse query\n~110ms]
    F --> G[Populate L1 + L2\nReturn ~130ms]

    H[Ingestion Worker\nafter successful insert] -->|DEL market:candles:X:*| B
```

**Why two tiers instead of one?**

A single cache with one TTL creates a choice: short TTL means frequent cache misses, high DB load. Long TTL means stale data.

Two tiers with different TTLs and different data shapes solve this:

| | L1 | L2 |
|--|----|----|
| Redis db | 0 | 1 |
| What's cached | Pre-aggregated candles (OHLCV per interval) | Raw tick ranges |
| TTL | 10 seconds | 60 seconds |
| Invalidation | Active (deleted by ingestion worker on insert) | Passive (TTL expiry only) |
| Target hit rate | ~80% | ~14% |

L1 is aggressively invalidated — every ingestion cycle deletes the relevant keys, so cached candles are never more than 10 seconds stale. L2 is left to expire naturally — raw tick ranges don't change (historical data is immutable), so a 60-second TTL is safe.

---

## TTL Design

TTL values are not arbitrary. They're derived from the ingestion frequency.

**Ingestion runs every 10 seconds.** The L1 TTL is 10 seconds. This means:
- Worst case: a user gets data that is 10 seconds old (one ingestion cycle behind)
- Best case: a user gets data that is < 1 second old (just invalidated and repopulated)
- Average: ~5 seconds stale

For an industrial monitoring dashboard, 10-second staleness is acceptable. If near-real-time was required (< 1 second), the architecture would shift to WebSocket-first, with the REST API serving only historical data.

---

## Cache Invalidation Logic

```python
def invalidate_asset_cache(asset: str) -> int:
    """
    Delete all L1 keys for a given asset.

    Uses SCAN instead of KEYS to avoid blocking Redis on large keyspaces.
    KEYS is O(N) and blocks the Redis event loop — dangerous in production.
    SCAN is O(N) but non-blocking, returns results in batches.
    """
    pattern = f"market:candles:{asset}:*"
    cursor = 0
    deleted = 0

    while True:
        cursor, keys = redis_l1.scan(cursor, match=pattern, count=100)
        if keys:
            deleted += redis_l1.delete(*keys)
        if cursor == 0:
            break

    return deleted
```

One non-obvious decision: **L2 is NOT actively invalidated**. Historical tick data is immutable — once a sensor reading is in ClickHouse, it never changes. So a cached raw tick range from 60 seconds ago is still accurate. Active invalidation on L2 would add complexity with no correctness benefit.

---

## Cache Stampede Prevention

A cache stampede occurs when a popular key expires simultaneously for many users — they all miss the cache at the same moment and all hit the database together.

This is mitigated with **probabilistic early recomputation** (PER):

```python
import math, random

def get_with_per(key: str, beta: float = 1.0):
    """
    Return cached value. Probabilistically trigger early recomputation
    before expiry to prevent stampede.

    beta: higher = more aggressive early recomputation.
    """
    value, ttl_remaining = redis.get_with_ttl(key)
    if value is None:
        return None

    # Recompute early if remaining TTL is short and we "win" the lottery
    recompute_now = -ttl_remaining < beta * math.log(random.random())
    if recompute_now:
        return None   # treat as miss — caller will recompute and repopulate

    return value
```

In practice, the ingestion worker's active invalidation handles most of the freshness problem. PER is a secondary defence for L2 keys that are accessed by many users near their TTL boundary.

---

## Memory Budget

Redis is configured with `maxmemory 256mb` and `allkeys-lru` eviction. If Redis runs out of memory, it evicts the least-recently-used keys — the cache degrades gracefully by losing cold keys, never by crashing.

Estimated memory usage at steady state:
- L1 keys: ~50 assets × 4 intervals × 1KB per cached response = ~200KB. Negligible.
- L2 keys: ~1,000 active range queries × 10KB average = ~10MB. Still negligible.

The Redis memory budget is almost entirely headroom. This is intentional — the Celery broker also uses Redis (separate db=2 and db=3), and running the broker out of memory would be catastrophic.
