# Architecture

```text
 Yesmine's PC (app node)                         Nour's PC (data node)
 ┌──────────────────────────────┐   Tailscale   ┌───────────────────────────────────────────┐
 │ OpenTelemetry Demo + flagd   │               │ Kafka 4 (KRaft, 1 broker)                 │
 │  └ otel-collector ─kafka/sentinel───────────▶│  otel.metrics │ otel.traces │ otel.logs   │
 │                              │     :9092     │       │              │             │       │
 │ detector  ◀── Redis KPI series ──────────────┤ metrics-cons.   traces-cons.   logs-cons.   │
 │ analyzer  ──▶ LLM (Groq / offline fallback)  │  │      │        │      │         │        │
 │ dashboard (Streamlit :8501)  │ Mongo/Redis/  │ MongoDB Redis   MongoDB Neo4j  Elasticsearch│
 │ k6 ─────────────────────────────▶ :8090      │ bench-api (profile bench)                 │
 │ experiments.scenarios (flagd)│  Neo4j/ES     │ db-users (one-shot, access control)       │
 └──────────────────────────────┘               └───────────────────────────────────────────┘
```

## Data flow

1. **Telemetry export** ([`config/otel-collector/`](../config/otel-collector/)) — The demo's OTel Collector exports OTLP/JSON to Kafka through a single exporter, `kafka/sentinel`, with one topic per signal (`otel.metrics`, `otel.traces`, `otel.logs`). Its `span_metrics` connector emits RED metrics every 15 s so each 30 s window receives two data points.
2. **Ingestion consumers** ([`ingestion/`](../ingestion/)) — Three consumers on the data node write each signal and commit Kafka offsets only after each batch write:
   - `metrics-consumer` → 30 s windows. Per service: request rate, error rate, and p50/p95/p99 latency (`service_kpis`), plus every other metric per window (`metric_windows`) in MongoDB; latest window, 2 h KPI series, and pub/sub notifications on `sentinel:kpi` in Redis.
   - `traces-consumer` → every span in MongoDB (`spans`, 6 h TTL); the service call graph and infrastructure dependencies (`CALLS` / `USES`) in Neo4j, flushed every 10 s.
   - `logs-consumer` → Elasticsearch daily indices (`sentinel-logs-YYYY.MM.DD`), 3-day retention.
3. **Detection** ([`detection/detector.py`](../detection/detector.py)) — Scores each new KPI window against the service's own baseline (z-score with 10 min warm-up and noise floors for ≥ 5 calls/window; two low-volume rules for `< 5` calls/window), excluding active experiments and recent incidents ([`detection/baseline.py`](../detection/baseline.py)), and opens incidents in MongoDB deduplicated for 5 min with Redis `SET NX EX`.
4. **AI analysis** ([`analysis/incident_analyzer.py`](../analysis/incident_analyzer.py)) — Atomically claims open incidents (`open` → `analyzing`) and gathers bounded evidence from all four databases ([`analysis/evidence_builder.py`](../analysis/evidence_builder.py)): KPI history, error and slow spans, error logs, neighbours, upstream impact, and dependencies. It computes an observability trust score (`0–100`, [`analysis/trust.py`](../analysis/trust.py)), requests an LLM report (with a deterministic offline fallback in [`analysis/llm_client.py`](../analysis/llm_client.py)), and proposes rule-based actions ([`analysis/actions.py`](../analysis/actions.py)). `notify` and `annotate` run automatically; `disable_feature_flags` waits for an operator (unless `AUTO_ROLLBACK=true` and confidence/volume gates pass). [`analysis/graph_tools.py`](../analysis/graph_tools.py) also provides *what-if* blast radius, silent-service detection, and root-cause ranking.
5. **Dashboard** ([`dashboard/app.py`](../dashboard/app.py)) — Displays the live pipeline strip, services, dependency graph, and incident stories, and records operator decisions; every incident and action change is written to MongoDB `audit`.
6. **Action execution** — Once an action is approved, the analyzer claims it atomically (`approved` → `executing`), executes it (for `disable_feature_flags`, updating the demo's `demo.flagd.json` in place), and records the final status (`done`, `manual`, or `failed`) in `audit`.

Data contract: [data-model.md](data-model.md). Message formats: [telemetry-formats.md](telemetry-formats.md).

## Why each database

| Access pattern | Store | Why |
|---|---|---|
| Latest state and 2 h series per service, read every 15 s by the detector | **Redis** | In-memory hash and list reads; pub/sub when a window closes; TTL dedup locks |
| KPI history, spans, incidents, experiments, audit trail | **MongoDB** | Flexible documents, compound & TTL indexes, atomic per-action transitions |
| Service call graph, upstream impact, root-cause traversal | **Neo4j** | Variable-length path queries (`CALLS*1..depth`) |
| Log search and aggregations | **Elasticsearch** | Full-text search and `terms` aggregations |

The comparative study (E1–E5, [benchmarks.md](benchmarks.md)) measures each specialized store against MongoDB as the general-purpose alternative. See also [ADR 0001](adr/0001-polyglot-persistence.md).

## Network, ports & resilience

| Port | Service | Node | Purpose |
|---|---|---|---|
| `9092` | Kafka (EXTERNAL listener) | Data | OTLP/JSON ingestion from collector & integration/recovery probes |
| `27017` | MongoDB | Data | Telemetry KPIs, spans, incidents, experiments, audit |
| `6379` | Redis | Data | Live KPI series, heartbeats, dedup locks, notifications |
| `7474` / `7687` | Neo4j HTTP / Bolt | Data | Neo4j Browser and Cypher queries |
| `9200` | Elasticsearch | Data | Log indexing and search |
| `5601` | Kibana (`--profile kibana`) | Data | Optional log exploration UI |
| `8090` | `bench-api` (`--profile bench`) | Data | HTTP wrapper for E1–E5 k6 benchmarks |
| `8501` | Streamlit Dashboard | App | Operator & viewer UI |
| `8080` | OpenTelemetry Demo | App | Target shop & `/feature/` flagd UI |

- **Deployment**: [`docker-compose.data.yml`](../docker-compose.data.yml) (`sentinel-data`) on the data node ([deployment.md](deployment.md)); [`docker-compose.app.yml`](../docker-compose.app.yml) (`sentinel-app`) on the app node.
- **Network isolation**: Ports are bound strictly to each host's Tailscale IP (`BIND_IP`), and [Tailscale ACLs](../infra/tailscale/acl.hujson) allow only the ports above between `yesmine-pc` and `nour-pc`.
- **Startup & failure handling**: App services run [`common/connectivity.py`](../common/connectivity.py) at startup—fatal auth/permission errors exit immediately with code `78` (`EX_CONFIG`) and a clear `.env` hint without printing secrets, while unreachable stores log a warning and retry. Use [`docker-compose.fallback.yml`](../docker-compose.fallback.yml) to force offline LLM reports when conserving API quota.
- **Security & experiments**: Least-privilege database users and audit trail are detailed in [security.md](security.md); fault injection and evaluation are detailed in [experiments.md](experiments.md).
