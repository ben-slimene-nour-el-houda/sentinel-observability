# 04 — Dashboard

Implementation: [`dashboard/app.py`](../../dashboard/app.py), [`dashboard/view.py`](../../dashboard/view.py), [`dashboard/story.py`](../../dashboard/story.py), [`dashboard/pipeline.py`](../../dashboard/pipeline.py), [`dashboard/auth.py`](../../dashboard/auth.py).

A Streamlit application served on port `8501` (bound only to the app node's Tailscale IP). It uses the same `storage/` helpers with least-privilege `sentinel_app` credentials and caches reads via `@st.cache_data` (`10 s` for live KPIs/incidents/audit/notifications, `30 s` for the Neo4j service graph, `60 s` for connection health and experiments, and `120 s` for incident evidence).

## Pages

Designed to be self-explanatory without reading source code: plain-English labels instead of raw field names, explicit units on every metric, inline glossary tooltips (`z-score`, `p95`, `trust score`, `blast radius`, etc., also listed in the sidebar under *What do these words mean?*), and consistent status encoding (green OK/Healthy, orange Late/Degraded, red Down).

| Page | Shows | Data source |
|---|---|---|
| **Overview** (*How Sentinel works, live*) | One-sentence summary; horizontal pipeline strip (`Demo shop` → `Collector` → `Kafka` → `Consumers` → 4 DBs → `Detector` → `Analyzer` → `Actions`) with state, metric count, and last sign of life; service health chips (`Healthy` / `Degraded` / `Down`), active incidents (unresolved, last 15 min), and time since last detection; plain-English active incident summaries with **Open story** links | Uses `storage.status.pipeline_status()` if present, otherwise [`dashboard/pipeline.py`](../../dashboard/pipeline.py) reads Redis heartbeats/keys, MongoDB spans/KPIs/incidents/audit, Neo4j nodes/edges, and Elasticsearch log counts |
| **Incident story** | Plain-English summary; step-by-step vertical timeline with inter-step delays (`Fault injected` → `Anomaly detected` → `Evidence gathered` → `AI report written` → `Fix proposed` → `Approved`/`Rejected` → `Fix applied` → `Service recovered`); *Why we think so* evidence list badged by source DB; tabbed AI report (*Facts*, *Hypotheses*, *What to do*, *Full report*) with trust score and detection confidence; operator **Approve** / **Reject** / **Mark resolved** / **Resolve all…** and optional audit trail | MongoDB (`incidents`, `audit`, `experiments`, `service_kpis`, `spans`), Redis, Neo4j, Elasticsearch (evidence built read-only via `analysis.evidence_builder`) |
| **Services** | Per-service health cards (`Healthy`/`Degraded`/`Down`, hiding services silent for > 1 h); 2 h Altair charts of request rate, error rate, and latency (`median`, `p95`, `p99`) with incident windows shaded red (from `window_start` until operator fix applied) | Redis (`sentinel:kpi:latest:*`, `sentinel:kpi:series:*`), MongoDB (`incidents`) |
| **Dependency graph** | Graphviz call graph coloured by health with databases/queues as cylinders; *What if this service fails?* selector computing upstream blast radius, hop distance, share of calls affected, and user-facing entry points (preselecting any active incident service) | Neo4j (`get_service_graph`), [`analysis/graph_tools.py`](../../analysis/graph_tools.py) (`what_if`) |

**Live and Demo modes**: *Live* refreshes the active page body every `10 s` inside a `st.fragment`. *Demo mode* enables Live refresh, enlarges typography, and hides raw detail tables and automatic-action noise for presentations. Views are bookmarkable via URL query parameters:
- `?page=Incident+story&incident=<id>&demo=1`
- `?page=Services&service=payment`
- `?page=Dependency+graph&focus=payment`

Full screenshots of a `paymentFailure` walkthrough (4 December 2026: injected 16:54:40 UTC, detected after `86 s`, rollback applied `19 s` after approval, recovered `57 s` later) are documented in [screenshots](screenshots/README.md).

## Roles & security

Viewers are strictly read-only by default. Signing in as an operator in the sidebar (`name` + `OPERATOR_PASSWORD`) unlocks **Approve**, **Reject**, **Mark resolved**, and **Resolve all…** (bulk-resolving `open` and `action_proposed` incidents while leaving `analyzing` incidents untouched). All mutations pass through `decide_action` or `update_incident` with `actor="operator:<name>"`, and UI error messages pass through `view.redact()` so IP addresses and URI credentials are never displayed.

## Failure behaviour

- Startup/cached health checks (`connection_problems()` over MongoDB, Redis, Neo4j) surface auth, permission, or reachability problems as red banners naming the database, user, and `.env` variable without crashing the UI.
- Every data fetch runs inside `safe(...)`, degrading gracefully to an inline `st.warning` per unavailable section while keeping other pages functional.

## Limits

- **Polling, not push**: Live mode polls every 10 s (Redis `sentinel:kpi` pub/sub exists but is not wired to Streamlit).
- **Session auth**: single shared `OPERATOR_PASSWORD`; login state resets on browser tab close or server restart.
- **Single-process concurrency**: intended for small teams / demo audiences rather than high-concurrency multi-tenant load.
