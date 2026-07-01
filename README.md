# Real-Time IoT Analytics — Architecture Playbook

A detailed engineering breakdown of the architecture behind a production system that processes **billions of IoT sensor events daily**, serves sub-100ms dashboard queries, and renders 50,000+ data points at 60fps.

This is not a code repository. It is a written record of every significant architectural decision, tradeoff, and hard-won lesson from building a real enterprise analytics platform — documented in a way that client confidentiality permits.

---

## Who This Is For

Engineers and engineering managers evaluating senior candidates who claim "production data engineering experience." This document is the evidence behind that claim. Read it critically.

---

## The System

A real-time monitoring dashboard for a large-scale industrial operation. The platform:

- Ingests sensor telemetry from thousands of IoT devices every few seconds
- Stores billions of time-series data points with sub-second query latency on aggregations
- Serves a multi-tenant analytics dashboard with role-based data isolation
- Renders interactive visualisations of 50,000+ data points at 60fps in the browser

The architecture decisions documented here emerged from real constraints: a legacy system that couldn't scale, a client with strict security requirements, and a team of 17 engineers across backend, frontend, DevOps, and AI/ML.

---

## Document Index

| Document | What It Covers |
|----------|---------------|
| [01 — System Overview](./docs/01-system-overview.md) | Architecture diagram, component responsibilities, data flow |
| [02 — Data Ingestion Pipeline](./docs/02-ingestion-pipeline.md) | How sensor data moves from device to storage reliably |
| [03 — Storage Strategy](./docs/03-storage-strategy.md) | Why ClickHouse, schema design, partitioning, TTL |
| [04 — Caching Layer](./docs/04-caching-layer.md) | Multi-tier Redis strategy, TTL design, invalidation logic |
| [05 — Frontend Rendering](./docs/05-frontend-rendering.md) | 60fps at 50k points — Canvas vs SVG, ECharts decisions |
| [06 — Security & RBAC](./docs/06-security-rbac.md) | Azure AD integration, row-level isolation, JWT strategy |
| [ADR-001](./adr/001-clickhouse-over-timescaledb.md) | Why ClickHouse over TimescaleDB and InfluxDB |
| [ADR-002](./adr/002-redis-multitiered-caching.md) | Why two Redis tiers instead of one |
| [ADR-003](./adr/003-monorepo-structure.md) | Why a monorepo over separate services |
| [Benchmarks](./benchmarks/clickhouse-vs-postgres.md) | Query performance comparison with real numbers |

---

## The Hardest Problems

Three problems took the most time and produced the most durable solutions:

**1. Data alignment across time zones.**
Sensor data arrived timestamped in local device time. Devices were distributed across multiple regions. Aggregation queries that crossed timezone boundaries produced incorrect results — silently. The fix was non-trivial: normalisation at ingestion time, not query time, with explicit UTC enforcement at the storage layer and a PySpark validation pass that flagged out-of-sequence events before they reached ClickHouse.

**2. 95% dashboard load time reduction without a rewrite.**
The legacy dashboard took 18-22 seconds to load. The constraint was we couldn't change the underlying data model. The solution was a multi-tiered Redis caching strategy where pre-aggregated views were computed at ingestion time and cached with TTLs matched to ingestion frequency. The dashboard load time dropped to under 1 second. See [04 — Caching Layer](./docs/04-caching-layer.md) for the full breakdown.

**3. Rendering 50,000+ data points without frame drops.**
SVG-based charting libraries create one DOM node per data point. At 50,000 points, that's 50,000 DOM nodes — browsers choke. The switch to Canvas-based rendering (ECharts) reduced DOM node count to effectively zero regardless of dataset size. See [05 — Frontend Rendering](./docs/05-frontend-rendering.md).

---

## What This Document Is Not

It is not a tutorial. It does not explain what ClickHouse is or why Redis exists.
It assumes the reader is an experienced engineer who wants to understand *decisions*, not definitions.
