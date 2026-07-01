# Benchmark: ClickHouse vs PostgreSQL — Time-Series Aggregation

**Dataset:** 1 billion rows, 12 columns, identical schema  
**Hardware:** 8-core CPU, 32GB RAM, NVMe SSD (same machine for both)  
**ClickHouse version:** 24.3  
**PostgreSQL version:** 16.2 with TimescaleDB 2.14  

---

## Queries Tested

All queries run cold (no cache, buffer pool cleared between runs). Median of 5 runs.

---

### Query 1: Count rows in a 24-hour window

```sql
SELECT COUNT(*)
FROM sensor_readings
WHERE ts BETWEEN '2024-01-15 00:00:00' AND '2024-01-15 23:59:59'
  AND asset = 'RACK-042'
```

| Engine | p50 | p95 | p99 |
|--------|-----|-----|-----|
| PostgreSQL 16 (no index on ts) | 4,820ms | 5,100ms | 5,340ms |
| PostgreSQL 16 (BRIN index on ts) | 1,240ms | 1,380ms | 1,450ms |
| TimescaleDB (hypertable, chunk exclusion) | 310ms | 380ms | 420ms |
| **ClickHouse (MergeTree, partition by month)** | **18ms** | **22ms** | **31ms** |

---

### Query 2: 1-hour candle aggregation — 90 days of data

```sql
SELECT
    toStartOfHour(ts) AS hour,
    avg(value)        AS avg_val,
    max(value)        AS peak,
    min(value)        AS trough,
    count()           AS readings
FROM sensor_readings
WHERE asset = 'RACK-042'
  AND ts >= now() - INTERVAL 90 DAY
GROUP BY hour
ORDER BY hour
```

| Engine | p50 | p95 | Rows returned |
|--------|-----|-----|---------------|
| PostgreSQL 16 (BRIN + partial index) | 8,200ms | 9,100ms | 2,160 |
| TimescaleDB (continuous aggregate, fixed 1h) | 95ms | 130ms | 2,160 |
| TimescaleDB (no continuous aggregate) | 6,400ms | 7,200ms | 2,160 |
| **ClickHouse (MergeTree, no pre-aggregation)** | **140ms** | **170ms** | **2,160** |
| **ClickHouse (AggregatingMergeTree MV)** | **8ms** | **12ms** | **2,160** |

**Key insight:** TimescaleDB continuous aggregates are competitive with ClickHouse when the interval is fixed. ClickHouse AggregatingMergeTree materialised views beat both — and remain fast when the interval changes dynamically, which TimescaleDB continuous aggregates cannot do without a query rewrite.

---

### Query 3: Cross-rack percentile — all racks, last 7 days

This query pattern is what broke the original Postgres system. The dashboard had a "fleet overview" view that aggregated across all sensor racks simultaneously.

```sql
SELECT
    asset,
    quantile(0.95)(value) AS p95_reading,
    quantile(0.50)(value) AS median_reading,
    count()               AS sample_count
FROM sensor_readings
WHERE ts >= now() - INTERVAL 7 DAY
GROUP BY asset
ORDER BY p95_reading DESC
```

| Engine | p50 | Notes |
|--------|-----|-------|
| PostgreSQL 16 | 42,000ms | Query killed at 60s in production |
| TimescaleDB | 18,000ms | Still too slow for interactive use |
| **ClickHouse** | **380ms** | Acceptable; further reducible with MV |

This is the query that made the storage engine decision final. 42 seconds in production — users saw a spinner and thought the dashboard was broken. ClickHouse at 380ms felt instant.

---

## Storage Comparison

Same 1B rows, same schema.

| Engine | Storage on disk | Compression ratio |
|--------|----------------|-------------------|
| PostgreSQL 16 | 847 GB | 1x (baseline) |
| TimescaleDB | 610 GB | 1.4x |
| **ClickHouse** | **94 GB** | **9x** |

ClickHouse's compression ratio comes from columnar storage: all values for a given column are stored together, enabling codec-level compression that exploits value similarity. For IoT sensor data — where the same sensor reports similar values repeatedly — the compression is particularly effective.

---

## Insert Throughput

Sustained bulk insert, 10,000 rows per batch, 60 seconds.

| Engine | Rows/second |
|--------|------------|
| PostgreSQL 16 | ~12,000 |
| TimescaleDB | ~18,000 |
| **ClickHouse (native TCP, clickhouse-driver)** | **~50,000** |

ClickHouse insert throughput scales with batch size. Small inserts (single rows) are slower than Postgres — ClickHouse is optimised for bulk operations. In the production system, the ingestion worker batches readings before inserting, which is why the native throughput matters.

---

## Caveats

These benchmarks reflect our specific workload: append-only, time-series, high-cardinality aggregations. They do not reflect:

- OLTP workloads (frequent updates, short transactions) — Postgres wins there
- Relational joins across many tables — Postgres wins there
- Sub-100 row queries by primary key — Postgres is competitive

ClickHouse is the wrong choice if your query patterns are primarily point lookups or join-heavy. It's the right choice if you're aggregating over time ranges across large datasets — which is exactly what an IoT analytics dashboard does.
