# 01 — System Overview

## What the System Does

A real-time analytics platform for monitoring industrial IoT sensor data. Thousands of sensors report telemetry every few seconds. The platform ingests this data, stores it efficiently for long-term querying, and serves a multi-tenant dashboard that any authorised user can open and see live data within 1 second.

The primary engineering constraint: **latency over completeness**. A dashboard that loads in 800ms with data that is 10 seconds old is more valuable to the operator than a dashboard that loads in 20 seconds with perfectly fresh data.

---

## System Architecture

```mermaid
graph TB
    subgraph Ingestion
        A[IoT Devices / Sensors] -->|HTTPS POST every 10s| B[Ingestion API\nDjango + DRF]
        B -->|validated rows| C[Celery Worker]
        C -->|bulk insert| D[(ClickHouse\nMergeTree)]
        C -->|invalidate keys| E[(Redis\nL1 + L2 cache)]
        C -->|push event| F[Django Channels\nWebSocket broker]
    end

    subgraph Query Path
        G[Next.js 15 Frontend] -->|REST /api/v1/candles/| H[Django API]
        H -->|L1 hit| E
        H -->|L1 miss → L2 hit| E
        H -->|L2 miss| D
        D -->|results| H
        H -->|JSON response| G
    end

    subgraph Live Updates
        F -->|WebSocket push| G
    end

    subgraph Auth
        I[Azure AD] -->|RBAC claims| B
        I -->|RBAC claims| H
    end
```

---

## Component Responsibilities

| Component | Responsibility | Technology |
|-----------|---------------|------------|
| Ingestion API | Receive, validate, and queue sensor payloads | Django 5 + DRF |
| Celery Worker | Bulk-insert to ClickHouse, invalidate cache, broadcast | Celery 5 + Redis |
| ClickHouse | Primary time-series store — durable, queryable | ClickHouse 24 (MergeTree) |
| Redis L1 | Pre-aggregated candle cache (TTL: 10s) | Redis 7, db=0 |
| Redis L2 | Raw tick range cache (TTL: 60s) | Redis 7, db=1 |
| Django API | Serve REST queries, route WebSocket connections | Django + Channels + Daphne |
| Next.js Frontend | Dashboard UI, real-time updates, chart rendering | Next.js 15, ECharts (Canvas) |
| Azure AD | Identity provider, RBAC group claims | OAuth2 / OIDC |

---

## Data Flow — Single Sensor Reading

```mermaid
sequenceDiagram
    participant S  as IoT Sensor
    participant A  as Ingestion API
    participant W  as Celery Worker
    participant CH as ClickHouse
    participant R  as Redis
    participant WS as WebSocket
    participant UI as Dashboard

    S  ->> A  : POST /ingest/ {sensor_id, value, ts}
    A  ->> A  : Validate + batch (wait for N readings or T seconds)
    A  ->> W  : Dispatch celery task with batch
    W  ->> CH : INSERT INTO sensor_readings (bulk)
    W  ->> R  : DEL cache keys for affected assets
    W  ->> WS : group_send("dashboard_updates", payload)
    WS ->> UI : WebSocket push → chart updates live

    Note over UI,CH: On next REST request
    UI ->> A  : GET /api/v1/candles/?asset=RACK-042&interval=1h
    A  ->> R  : GET cache key
    R  ->> A  : MISS
    A  ->> CH : SELECT aggregation query
    CH ->> A  : 2,160 rows (90d × 24h)
    A  ->> R  : SET cache key (TTL 10s)
    A  ->> UI : JSON response (110ms total)
```

---

## Deployment Topology

```mermaid
graph LR
    subgraph Railway
        API[Django API\nDaphne ASGI]
        W1[Celery Worker]
        W2[Celery Beat]
        CH[(ClickHouse)]
        RD[(Redis)]
    end

    subgraph Vercel
        FE[Next.js Frontend\nEdge CDN]
    end

    subgraph Azure
        AD[Azure AD\nIdentity]
    end

    FE -->|REST + WS| API
    API --- W1
    W1 --- CH
    W1 --- RD
    API --- RD
    AD -->|OIDC tokens| API
```

---

## Key Numbers

| Metric | Value | Notes |
|--------|-------|-------|
| Sensor readings/second (peak) | ~10,000 | Across all devices |
| Rows in ClickHouse (90 days) | ~1 billion | Depends on sensor count |
| API p50 latency (cache hit) | 8ms | Redis L1 |
| API p99 latency (cache hit) | 24ms | Redis L1 |
| API latency (DB query) | ~110ms | ClickHouse cold |
| Cache hit rate | ~94% | Under normal load |
| Dashboard load time (before) | 18–22 seconds | Legacy system |
| Dashboard load time (after) | < 1 second | With caching strategy |
| Chart render — 50k points | 60fps | ECharts Canvas |
| Team size | 17 engineers | BE + FE + DevOps + AI/ML |
