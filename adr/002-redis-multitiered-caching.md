# ADR-002 — Multi-Tiered Redis Caching over Single Cache

**Date:** 2024-Q1  
**Status:** Accepted  
**Context:** Cache architecture for a dashboard with 18-22 second load times that needed to serve sub-second responses

---

## Context

The legacy dashboard made 6–8 ClickHouse queries per page load, each taking 2–5 seconds. Total load time: 18–22 seconds. The data being queried was largely the same across users — aggregated candles for the same assets at the same intervals.

Three caching approaches were considered:

1. **Single Redis cache** — one TTL, one key schema, simple
2. **Multi-tier Redis cache** — L1 for hot aggregates, L2 for raw data, different TTLs
3. **CDN edge caching** — cache API responses at Cloudflare/similar

---

## Decision

**Multi-tier Redis cache (L1 + L2).**

---

## Why Not Single Cache

A single cache forces a TTL compromise. The two conflicting requirements:

- **Freshness:** dashboard should show data no more than 10 seconds old (ingestion runs every 10s)
- **Hit rate:** cache must absorb 94%+ of requests to achieve the load time target

With a single TTL of 10 seconds, every key expires every 10 seconds. Under load, hundreds of users hitting the same asset key simultaneously would create stampedes on expiry — all missing the cache at the same moment and hammering ClickHouse.

With a single long TTL (e.g., 60 seconds), the cache achieves high hit rates but data can be 60 seconds stale — unacceptable for an industrial monitoring dashboard where operators are watching live equipment.

The two-tier solution separates these concerns:
- L1 (10s TTL, actively invalidated): always fresh, frequently hit
- L2 (60s TTL, passive expiry): catches misses from L1, serves slightly staler data from a second Redis read rather than ClickHouse

---

## Why Not CDN Caching

CDN caching (Cloudflare, Fastly) caches at the network edge. Appealing for static or semi-static content.

Problems for this use case:
1. **Auth headers prevent caching.** API responses include `Authorization` header on request. CDNs don't cache authenticated responses by default (correctly).
2. **Cache invalidation is slow.** Purging a CDN key takes 1–5 seconds in most CDN products. Our invalidation window is 10 seconds — we'd spend most of it waiting for the purge.
3. **No L2 fallback.** CDN is binary: hit or miss. On miss, the request hits the origin with no intermediate layer.

CDN caching would work for public, unauthenticated endpoints (market overview). For the authenticated dashboard data, Redis is the right layer.

---

## Tradeoffs Accepted

| Tradeoff | Accepted Because |
|----------|-----------------|
| Two Redis databases to manage | Operational complexity is low; Redis is stateless, restartable |
| Cache invalidation bug could cause stale data | L1 TTL of 10s is a hard safety net — maximum staleness is bounded |
| Memory overhead | Two logical caches, but total memory use is < 15MB — negligible |
| Active invalidation code to maintain | The code is simple (SCAN + DEL by prefix); risk is low |

---

## Result

- Cache hit rate: ~94% under normal load
- API p50 (cache hit): 8ms
- API p99 (cache hit): 24ms
- Dashboard load time: < 1 second (from 18–22 seconds)
- ClickHouse query rate: reduced by ~94%
