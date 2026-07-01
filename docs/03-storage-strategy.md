# 03 — Storage Strategy

## Two Storage Systems, Two Jobs

The platform uses two databases for two different jobs:

| Database | What it stores | Why |
|----------|---------------|-----|
| ClickHouse | All sensor time-series data | Columnar, optimised for aggregation at scale |
| PostgreSQL | Users, devices, permissions, job schedules | Relational, transactional, well-understood |

ClickHouse is not a replacement for Postgres — it is a complement. Everything that needs ACID transactions, foreign key constraints, or row-level updates lives in Postgres. Everything that needs fast aggregation over billions of time-ordered rows lives in ClickHouse.

---

## ClickHouse Schema Design

```sql
CREATE TABLE sensor_readings
(
    -- Identifiers
    sensor_id   LowCardinality(String),  -- device ID (low cardinality = compressed well)
    rack_id     LowCardinality(String),  -- physical rack grouping
    asset       LowCardinality(String),  -- logical asset name

    -- Time
    ts          DateTime64(3, 'UTC'),    -- millisecond precision, always UTC

    -- Measurements
    value       Float64,
    unit        LowCardinality(String),

    -- Metadata (set at ingestion, never updated)
    inserted_at DateTime DEFAULT now(),
    is_backfill UInt8 DEFAULT 0         -- 1 if row was inserted via seed/replay
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (rack_id, sensor_id, ts)
TTL ts + INTERVAL 2 YEAR
SETTINGS index_granularity = 8192;
```

**Key decisions explained:**

**`LowCardinality(String)` for identifiers:**
When a string column has < ~10,000 distinct values (sensor IDs, rack IDs, asset names), ClickHouse encodes it as a dictionary-encoded integer internally. Query performance on `WHERE sensor_id = 'X'` improves 2-3x. Storage cost drops ~4x. This is the single highest-value schema optimisation for IoT data.

**`ORDER BY (rack_id, sensor_id, ts)`:**
ClickHouse's primary key IS the sort order of data on disk. Queries that filter on the leftmost columns are fastest — they skip entire file blocks. The most common query pattern is "all readings for this rack in this time range", so `rack_id` comes first. Single-sensor queries are also common, so `sensor_id` comes second. `ts` last, because time-range filtering benefits from sorting even when it's not the first key.

**`PARTITION BY toYYYYMM(ts)`:**
Monthly partitions let ClickHouse skip entire months of data when the query's time range doesn't span them. For a 90-day query, only 3 partitions are touched instead of the entire dataset.

**`TTL ts + INTERVAL 2 YEAR`:**
ClickHouse automatically drops data older than 2 years. No manual cleanup job needed. The TTL runs as part of the background merge process — no performance impact during ingestion or queries.

---

## Materialised Views for Pre-Aggregation

The most impactful performance optimisation was computing candle aggregations at insert time, not query time.

```sql
-- Computed as data arrives, stored permanently
-- Query time: O(pre-aggregated rows) instead of O(all raw rows)
CREATE MATERIALIZED VIEW candles_1h
ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(ts_bucket)
ORDER BY (asset, ts_bucket)
AS
SELECT
    asset,
    toStartOfHour(ts)         AS ts_bucket,
    argMinState(value, ts)    AS open,
    maxState(value)           AS high,
    minState(value)           AS low,
    argMaxState(value, ts)    AS close,
    countState()              AS sample_count
FROM sensor_readings
GROUP BY asset, ts_bucket;
```

**Result:** A 90-day 1-hour candle query that previously scanned ~200M rows now scans ~2,160 rows (90 days × 24 hours). Query time drops from 8,000ms to 8ms.

Three materialised views exist: 1-minute, 1-hour, 1-day. The 5-minute and custom intervals fall back to querying raw `sensor_readings` with ClickHouse's fast aggregation engine — still fast enough for interactive use at < 200ms.

---

## What ClickHouse Cannot Do (and Postgres Handles)

| Operation | Why ClickHouse is wrong for it | Postgres handles it |
|-----------|-------------------------------|---------------------|
| `UPDATE sensor_readings SET value = X WHERE id = Y` | Mutations in ClickHouse are async, expensive, not atomic | ✓ |
| `SELECT * FROM users JOIN permissions ON ...` | ClickHouse joins are hash-based, slow for small lookup tables | ✓ |
| `BEGIN TRANSACTION` | ClickHouse has no multi-statement transactions | ✓ |
| Device registry lookups | 10,000 rows, frequently updated — Postgres is faster | ✓ |

The mistake to avoid: using ClickHouse for everything because it's fast for one thing. It isn't fast for everything. Use the right tool.
