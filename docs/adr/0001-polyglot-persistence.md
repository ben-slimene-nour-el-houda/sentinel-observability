# ADR 0001: Polyglot persistence

- **Status**: accepted (revised 2026-12-03 after the first run on real demo data)
- **Date**: 2026-12-03

## Context

Sentinel ingests three telemetry signals (metrics, traces, logs) that yield four distinct access patterns:

1. Time-ordered metric history, spans, incidents, experiments, and an append-only audit trail.
2. Current per-service state and rolling windows read on every 15 s detection cycle.
3. A directed service call graph and dependency topology.
4. Free-text and severity-filtered application logs.

The project also aims to evaluate specialized NoSQL engines against a single general-purpose document store.

## Decision

Use one database per access pattern, decoupled from ingestion via Apache Kafka:

- **MongoDB**: per-service KPI windows (`service_kpis`, `metric_windows`, regular collections with unique indexes and TTL), spans (6 h TTL), incidents, experiments, and audit trail (`30 d` TTL).
- **Redis**: latest KPI window and a 2 h rolling series per service (the detector's input), pub/sub notifications per closed window (`sentinel:kpi`), consumer heartbeats, notifications, and incident deduplication (`SET NX EX`).
- **Neo4j**: service dependency graph built from parent/child spans (`:CALLS`), plus the databases and brokers each service uses (`:USES`).
- **Elasticsearch**: daily log indices (`sentinel-logs-YYYY.MM.DD`) with full-text search and error aggregations.

Kafka decouples ingestion from storage so each consumer scales, replays, and fails independently.

**Revision (2026-12-03)**: Metrics are pre-aggregated into 30 s windows by `metrics-consumer` and stored in regular MongoDB collections instead of raw points in a MongoDB time-series collection. Time-series collections do not support the idempotent `ReplaceOne(..., upsert=True)` upserts needed when replaying a window after a consumer restart, and the detector reads aggregated windows rather than raw points.

## Consequences

- More services to operate and secure ([security.md](../security.md)); memory limits are pinned on every container in [`docker-compose.data.yml`](../../docker-compose.data.yml).
- No cross-database transactions: consumers are idempotent via unique indexes and upserts ([data-model.md](../data-model.md)).
- Retention differs per store (spans 6 h, KPIs 7 days, logs 3 days, Kafka 6 h, audit 30 days) and is sized for a 20 GB laptop (~4.5 MB of spans per minute under demo traffic).
- Enables the comparative study (k6 benchmarks E1–E6, [benchmarks.md](../benchmarks.md)) comparing specialized stores directly against MongoDB.
