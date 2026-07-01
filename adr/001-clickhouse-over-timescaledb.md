# ADR-001 — ClickHouse over TimescaleDB and InfluxDB

**Date:** 2024-Q1  
**Status:** Accepted  
**Decision-maker:** Lead Architect  
**Context:** Storage engine selection for a time-series IoT analytics platform processing billions of events

---

## Context

We needed a storage engine capable of:

- Ingesting ~10,000 sensor readings per second at peak
- Returning aggregation queries (GROUP BY time interval) in under 200ms across billions of rows
- Supporting multi-tenant data isolation without partitioning the entire dataset per tenant
- Running on infrastructure the client already controlled (no managed cloud services)

Three candidates were evaluated: **ClickHouse**, **TimescaleDB**, and **InfluxDB**.

---

## Decision

**ClickHouse.**

---

## Evaluation

### TimescaleDB

TimescaleDB is PostgreSQL with a time-series extension. The appeal: our team already knew Postgres, the SQL dialect is identical, and migrations work exactly like a normal Postgres project.

The problem: it's still row-oriented storage underneath. Aggregation queries on billions of rows require reading significantly more data from disk than a columnar store. In our benchmarks against a representative dataset (1B rows, 12 columns), TimescaleDB aggregation queries ran 8-15x slower than ClickHouse on the same hardware.

The continuous aggregates feature (pre-materialised rollups) closed the gap significantly for fixed-interval queries, but fell apart when the query involved dynamic grouping or non-standard intervals. Our dashboard let users choose arbitrary time windows — that broke the continuous aggregate assumption.

TimescaleDB would have been the right choice if the dataset was under ~100M rows or the query patterns were fixed. It wasn't and they weren't.

### InfluxDB

InfluxDB is purpose-built for time-series and has strong tooling. The problem was the query language. InfluxQL (v1) is limited; Flux (v2) is powerful but has a steep learning curve and is effectively a second language the entire team would need to maintain.

More critically: InfluxDB's data model (measurement, tag, field) doesn't translate cleanly to multi-dimensional IoT data where the schema evolves. We had sensors with 40+ attributes, not all present on every reading. InfluxDB handles sparse data poorly — storage bloat and query complexity both increase significantly.

The commercial licensing model for InfluxDB 3.0 also introduced uncertainty for a client who wanted long-term cost predictability.

### ClickHouse

ClickHouse's columnar storage was purpose-built for aggregation over large datasets. Key properties that made the difference:

**Compression.** Columnar storage compresses repetitive values (like sensor IDs, asset names, status codes) at 6-10x. Our 1B-row dataset that took 800GB in Postgres took 90GB in ClickHouse on the same schema.

**Vectorised execution.** ClickHouse processes columns in SIMD-accelerated batches. Aggregation queries aren't just reading less data — they're computing faster on the data they do read.

**Materialised Views at insert time.** ClickHouse's `AggregatingMergeTree` materialised views compute rollups as data arrives, not at query time. Pre-aggregated 1-minute, 5-minute, and 1-hour candles exist before the query is issued. This was the key architectural feature that made sub-100ms responses possible at scale.

**Familiar SQL.** Unlike Flux, ClickHouse SQL is standard enough that the team was productive within a week.

---

## Tradeoffs Accepted

| Tradeoff | Accepted Because |
|----------|-----------------|
| No transactions / no row updates | IoT sensor data is append-only; we never update historical readings |
| `UPDATE` is expensive (mutation, not in-place) | Corrections are rare; we handle them via a separate correction log |
| Joins are slower than Postgres | Dashboard queries are single-table aggregations; joins are rare |
| Smaller community than Postgres | Mitigated by strong official documentation and active GitHub |
| Ops complexity (ClickHouse-specific config) | Accepted; DevOps engineer owned ClickHouse configuration |

---

## What We'd Do Differently

The main friction point was the local development experience. ClickHouse in Docker is heavy — it takes 2-3 minutes to start on a developer laptop and requires explicit memory limits to avoid consuming available RAM. TimescaleDB's lighter local footprint would have sped up the developer feedback loop.

If building again, we'd invest earlier in a shared development ClickHouse instance rather than expecting every engineer to run a local one.
