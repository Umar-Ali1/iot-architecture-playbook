# 02 — Data Ingestion Pipeline

## The Problem

10,000 sensor readings per second need to reach durable storage reliably. Three failure modes must be handled gracefully:

1. **Upstream spikes:** sensor traffic can spike 5x during maintenance events
2. **Downstream slowness:** ClickHouse bulk inserts occasionally take 500ms+
3. **Partial failures:** one sensor batch failing must not block others

A naive approach — HTTP request per sensor reading, synchronous DB insert — fails under any of these conditions.

---

## Pipeline Architecture

```mermaid
graph LR
    A[Sensors] -->|HTTPS batch POST| B[Ingestion API]
    B -->|validate| C{Valid?}
    C -->|No| D[Error log\n+ 400 response]
    C -->|Yes| E[Celery task queue\nRedis broker]
    E -->|worker picks up| F[Batch processor]
    F -->|bulk insert| G[(ClickHouse)]
    F -->|on failure| H[Retry with\nexponential backoff]
    H -->|max retries exceeded| I[Dead letter log\n+ alert]
    F -->|on success| J[Cache invalidation\n+ WS broadcast]
```

---

## Batching Strategy

Sensors don't send one reading at a time — the ingestion API collects readings into batches before inserting into ClickHouse.

**Why batch inserts matter for ClickHouse:**
ClickHouse is optimised for bulk operations. Inserting single rows is significantly slower than inserting 1,000 rows in one statement — the overhead per insert (network round trip, part creation, merge scheduling) dominates the actual write cost at small batch sizes.

Target batch size: **1,000–10,000 rows per insert**. The ingestion API buffers incoming readings for up to 2 seconds or until 1,000 readings accumulate, whichever comes first.

```python
# Simplified batching logic
BATCH_SIZE    = 1_000
BATCH_TIMEOUT = 2.0   # seconds

async def buffer_and_dispatch(readings: list[Reading]) -> None:
    buffer.extend(readings)
    if len(buffer) >= BATCH_SIZE or time_since_flush() > BATCH_TIMEOUT:
        await dispatch_batch(buffer.copy())
        buffer.clear()
```

---

## Retry Strategy

ClickHouse insert failures are retried with exponential backoff, capped at 3 retries. After 3 failures, the batch is written to a dead-letter log (a Postgres table) and an alert fires to the on-call engineer.

```
Attempt 1: immediate
Attempt 2: +2 seconds
Attempt 3: +4 seconds
Dead-letter: written to postgres.failed_batches
Alert: PagerDuty / Slack webhook
```

**Critical design decision:** Failed batches are NOT silently dropped. Every reading that enters the pipeline either reaches ClickHouse or appears in the dead-letter log. This gives operators a recovery path — dead-letter batches can be replayed once the underlying issue is resolved.

---

## Data Validation at Ingestion

Before any batch reaches Celery, the ingestion API validates:

| Field | Validation |
|-------|-----------|
| `sensor_id` | Must exist in the device registry (Postgres lookup, cached 60s) |
| `value` | Must be a finite float within sensor-configured bounds |
| `ts` | Must be within ±5 minutes of server time (rejects clock-drifted devices) |
| `unit` | Must match the sensor's registered unit of measure |

Invalid readings are rejected with a 400 response and logged for device diagnostics. They never enter the queue.

**Why validate at the edge, not in the worker?**
Validation in the worker means invalid data sits in the queue consuming resources before being discarded. Validation at the API boundary means it's rejected immediately — cheaper for the system, faster feedback for the device team.

---

## Timezone Normalisation — The Hard Part

The most complex problem in the ingestion pipeline was timezone handling.

Sensors reported timestamps in local device time. Devices were deployed across multiple regions (UTC+3, UTC+4, UTC+8). Aggregation queries that crossed midnight in the local timezone produced split candles — the 23:00–00:00 hour appeared as two partial candles in UTC because the boundary crossed a timezone offset.

**The fix:**
1. All timestamps are normalised to UTC at ingestion, not at query time
2. The sensor's timezone is stored in the device registry
3. A PySpark validation job runs hourly, flagging any rows where `ts` and `inserted_at` diverge by more than the expected sensor reporting interval — catches clock-drifted devices that slipped through the ±5 minute validation window

```python
# Normalisation at ingestion
from zoneinfo import ZoneInfo

def normalise_ts(raw_ts: datetime, sensor_timezone: str) -> datetime:
    tz = ZoneInfo(sensor_timezone)
    if raw_ts.tzinfo is None:
        # Treat naive timestamp as sensor-local time
        raw_ts = raw_ts.replace(tzinfo=tz)
    return raw_ts.astimezone(ZoneInfo("UTC"))
```

This was the bug that caused incorrect aggregations in the legacy system. Fixing it required a one-time backfill of ~200M rows in ClickHouse using an UPDATE mutation — which is expensive in ClickHouse and confirmed the decision to normalise at ingestion rather than at query time.

---

## Monitoring

The ingestion pipeline exposes three metrics, scraped by the ops dashboard:

| Metric | Alert threshold |
|--------|----------------|
| `ingestion.queue_depth` | > 10,000 tasks pending |
| `ingestion.insert_latency_p99` | > 2,000ms |
| `ingestion.dead_letter_count` | > 0 (any dead-lettered batch = alert) |
