# Sentinel

[![ci](https://github.com/Yassminefeki/sentinel-observability/actions/workflows/ci.yml/badge.svg)](https://github.com/Yassminefeki/sentinel-observability/actions/workflows/ci.yml)

**Sentinel watches a running microservice shop, detects anomalies from live telemetry, explains why using evidence across four NoSQL databases, and proposes a fix that an operator approves in one click.**

An academic NoSQL observability platform built around the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) (~15 microservices). Metrics, traces, and logs flow through Apache Kafka into the NoSQL database that best fits each access pattern:

| Signal / Data | Stored in | Why this database |
|---|---|---|
| Current state & 2 h KPI series per service | **Redis** | In-memory hash/list reads every 15 s by the detector, pub/sub on closed windows, `SET NX EX` dedup locks |
| KPI history, spans, incidents, experiments, audit trail | **MongoDB** | Flexible documents, compound & TTL indexes, atomic per-action transitions |
| Service call graph & infrastructure dependencies | **Neo4j** | Variable-length path queries for upstream blast radius, silent services, and root-cause ranking |
| Application logs | **Elasticsearch** | Full-text search and `terms` aggregations over error messages |

This polyglot persistence choice is documented in [ADR 0001](docs/adr/0001-polyglot-persistence.md) and backed by the E1–E6 comparative benchmark suite ([benchmarks](docs/benchmarks.md)).

![Dashboard overview during an injected payment fault](docs/report/screenshots/01-overview-fault.png)

---

## How it works

```text
OpenTelemetry Demo ─▶ OTel Collector ─▶ Kafka ─▶ 3 Consumers ─▶ MongoDB · Redis · Neo4j · Elasticsearch
                                                                             │
            Dashboard ◀── Action Engine ◀── AI Analyzer ◀── Detector ◀───────┘
```

1. **Ingest** ([`ingestion/`](ingestion/)) — Three Kafka consumers (`metrics-consumer`, `traces-consumer`, `logs-consumer`) read OTLP/JSON batches from `otel.metrics`, `otel.traces`, and `otel.logs`, aggregate 30 s KPI windows, store spans, update the Neo4j service/dependency graph every 10 s, and index daily logs in Elasticsearch.
2. **Detect** ([`detection/`](detection/)) — Every 15 s, the detector reads each service's 2 h KPI series from Redis (`sentinel:kpi:series:<service>`) and scores new 30 s windows against the preceding hour:
   - **Z-score rules** (`error_rate`, `p95_ms`, `request_rate`) with a 10-minute warm-up and per-metric noise floors for services with ≥ 5 calls/window.
   - **Low-volume rules** (`low_volume` errors and `low_volume_latency`) for services with `< 5` calls/window.
   - **Clean baselines & dedup**: excludes active experiment and recent incident windows ([`detection/baseline.py`](detection/baseline.py)) and deduplicates incidents for 5 min with Redis `SET NX EX`. See [Detection method and its limits](docs/report/01-detection.md).
3. **Analyze** ([`analysis/`](analysis/)) — The analyzer claims open incidents atomically (`open` → `analyzing`), gathers bounded evidence from all four stores ([`analysis/evidence_builder.py`](analysis/evidence_builder.py)), computes a 0–100 **observability trust score** ([`analysis/trust.py`](analysis/trust.py)), and requests a structured Markdown report (facts, root cause, impact, actions) from any OpenAI-compatible LLM (default: Groq). Without `LLM_API_KEY`—or on API timeout/rate limit—it writes a deterministic offline fallback report instead ([`analysis/llm_client.py`](analysis/llm_client.py)). See [AI analysis](docs/report/02-ai-analysis.md).
4. **Act** ([`analysis/actions.py`](analysis/actions.py)) — Rule-based action proposals ensure LLM output never triggers unvalidated actions: `notify` and `annotate` run automatically, while `disable_feature_flags` (edits the demo's `demo.flagd.json` in place) waits for an operator's **Approve** unless `AUTO_ROLLBACK=true` and both trust and detection confidence gates pass. Every state transition (`proposed` → `approved` → `executing` → `done`/`manual`/`failed`, or `rejected`) is an atomic MongoDB update recorded in the `audit` collection. See [Action engine](docs/report/03-action-engine.md).
5. **Visualize & Operate** ([`dashboard/`](dashboard/)) — A 4-page Streamlit app (`Overview`, `Incident story`, `Services`, `Dependency graph`) with live 10 s auto-refresh, a presentation **Demo mode** (`?demo=1`), operator sign-in, incident timelines, database-badged evidence, and interactive *What if this service fails?* blast-radius analysis ([`analysis/graph_tools.py`](analysis/graph_tools.py)). See [Dashboard](docs/report/04-dashboard.md) and [screenshots](docs/report/screenshots/README.md).

> **Measured end-to-end timing** (`paymentFailure` rehearsal, 4 Dec 2026): fault detected in **86 s**, AI report and proposed actions ready **21 s** later, flag rollback applied **19 s** after operator approval, and service recovered **57 s** after that.

---

## Architecture & Nodes

Sentinel is designed to run across two machines linked by **Tailscale**:

| Node | Machine | Compose file | Runs |
|---|---|---|---|
| **Data node** | Nour's PC | [`docker-compose.data.yml`](docker-compose.data.yml) | Kafka (KRaft), MongoDB, Redis, Neo4j, Elasticsearch, 3 ingestion consumers, `db-users` (one-shot ACL setup), optional Kibana & `bench-api` |
| **App node** | Yesmine's PC | [`docker-compose.app.yml`](docker-compose.app.yml) | OpenTelemetry Demo (cloned separately) + collector extras, `detector`, `analyzer`, `dashboard`, optional `k6` & `standalone` profile |

All ports are bound to each machine's Tailscale IP (`BIND_IP`) and restricted by [Tailscale ACLs](infra/tailscale/acl.hujson); nothing is exposed to the public internet. Full details: [Architecture](docs/architecture.md) and [Deployment](docs/deployment.md).

---

## Prerequisites & Pinned Stack

- **Docker Engine** with **Docker Compose v2**
- **Tailscale** on both PCs (same tailnet)
- **Python 3.12** for local development and tests
- **App node only**: a checkout of the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) pinned to commit `f03539f3` (`git checkout f03539f3`, collector-contrib `0.166.0`)

Validated component versions (2026-12-03):

| Component | Version |
|---|---|
| Apache Kafka (KRaft) | `apache/kafka:4.0.0` |
| MongoDB | `mongo:7.0.48` |
| Redis | `redis:7.4.12` |
| Neo4j | `neo4j:5.26.27-community` |
| Elasticsearch / Kibana | `8.15.0` |
| Python runtime | `python:3.12.16-slim` (packages pinned in [`requirements.txt`](requirements.txt)) |
| k6 load generator | `grafana/k6:2.4.0` |

---

## Quick Start

### 1. Data node (Nour's PC)

```bash
sudo ./scripts/host-prep.sh      # once: vm.max_map_count for ES, Docker starts after Tailscale
cp .env.example .env             # set NOUR_TS_IP, BIND_IP=<Nour's Tailscale IP>, and passwords
./scripts/data-node.sh up        # preflight checks, builds & starts stack, waits for health, verifies
```

Manual equivalent and useful checks:

```bash
docker compose -f docker-compose.data.yml up -d --build
./scripts/check-data-node.sh          # containers, ports, topic offsets, lag, heartbeats, row counts, memory
./scripts/check-data-node.sh peek     # print one raw message per Kafka topic
docker compose -f docker-compose.data.yml --profile kibana up -d kibana   # optional Kibana on :5601
```

Startup is ordered by health checks: `kafka` healthy → `kafka-init` creates topics → `db-users` applies least-privilege accounts (when configured) → consumers start once their stores are healthy (1–2 min on first boot). From the app node, run `./scripts/check-from-app-node.sh` to verify every Tailscale port from both host and container.

### 2. App node (Yesmine's PC)

```bash
cp .env.example .env             # set NOUR_TS_IP, YESMINE_TS_IP, BIND_IP=<Yesmine's Tailscale IP>, passwords
docker compose -f docker-compose.app.yml up -d --build
```

**Configure the OpenTelemetry Demo collector**:
1. Copy [`config/otel-collector/otelcol-config-extras.yml`](config/otel-collector/otelcol-config-extras.yml) (for `make start-minimal`) or [`otelcol-config-extras.noo11y.yml`](config/otel-collector/otelcol-config-extras.noo11y.yml) (for `make start-minimal-noo11y`) into the demo repo as `src/otel-collector/otelcol-config-extras.yml`.
2. Update `exporters.kafka/sentinel.brokers` in that file to `<NOUR_TS_IP>:9092` and read the pipeline-merge comments at the top of the file.
3. Open the dashboard at `http://<YESMINE_TS_IP>:8501`.

**Key `.env` options** (see [`.env.example`](.env.example)):

| Variable | Purpose |
|---|---|
| `LLM_API_KEY` | OpenAI-compatible API key (e.g., Groq `gsk_...`). Leave empty for deterministic offline fallback reports. |
| `LLM_MODEL` / `LLM_BASE_URL` | Model name (`.env.example` sets `openai/gpt-oss-120b`) and endpoint (defaults to Groq `https://api.groq.com/openai/v1`). |
| `OPERATOR_PASSWORD` | Enables **Approve**, **Reject**, and **Mark resolved** in the dashboard sidebar; empty = read-only for everyone. |
| `AUTO_ROLLBACK` | `false` by default (human approval required). Set `true` for confidence-gated automatic flag rollback. |
| `DEMO_FLAGD_DIR` | Path to the demo's `src/flagd` folder (default `../opentelemetry-demo/src/flagd`), mounted at `/flagd` in `analyzer`. |

> **Note:** The detector requires **10 minutes** of traffic per service (20 windows) to warm up its baseline before raising incidents.

**Offline LLM override** (e.g., to save Groq quota during load/recovery tests):

```bash
docker compose -f docker-compose.app.yml -f docker-compose.fallback.yml up -d analyzer
```

**Standalone mode** (local MongoDB, Redis, and Neo4j without the data node; does not include Kafka or Elasticsearch):

```bash
# Uncomment the standalone URIs in .env first, then:
docker compose -f docker-compose.app.yml --profile standalone up -d
```

---

## Local Development & Testing

```bash
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
ruff check . && ruff format --check . && pytest tests/unit
```

- **Unit tests** (`tests/unit/`) require no running databases (MongoDB uses `mongomock`, Redis and drivers are faked).
- **Integration & security tests** (`tests/integration/`) target the real data node and are skipped unless `SENTINEL_INTEGRATION=1` or `SENTINEL_SECURITY=1` is set (see [Deployment](docs/deployment.md) and [Security](docs/security.md)).
- **CI** ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs `ruff check`, `ruff format --check`, `pytest tests/unit`, and `docker compose config -q` on every pull request and push to `main`.

---

## Repository Layout

```text
.github/                 CI workflow, PR/issue templates, CODEOWNERS
analysis/                Evidence builder, trust score, LLM client, analyzer, action engine, graph tools
benchmarks/              Benchmark FastAPI service, k6 scripts (E1–E6), pipeline monitor, recovery & report tools
common/                  Environment configuration (config.py) and startup connectivity checks (connectivity.py)
config/otel-collector/   OTel Collector pipeline overrides for the OpenTelemetry Demo
dashboard/               Streamlit web app (app.py, auth.py, pipeline.py, story.py, view.py)
detection/               Z-score & low-volume detector, baseline exclusions, statistical primitives
docs/                    Architecture, data model, deployment, security, benchmarks, experiments, ADRs, report
experiments/             Flagd fault-injection scenarios and precision/recall/TTD evaluator
infra/                   Redis ACL startup script and Tailscale ACL policy
ingestion/               Kafka runner and metrics, traces, and logs consumers
reporting/               Evaluation Markdown/SVG report generator
scripts/                 Data-node orchestration, health checks, host prep, credential generator, synthetic telemetry
storage/                 MongoDB, Redis, Neo4j, Elasticsearch clients, access-control setup, and JSON schemas
tests/                   Unit tests (221 tests) and data-node integration/security tests
```

---

## Documentation

| Topic | Document(s) |
|---|---|
| Architecture, data flow & ports | [Architecture](docs/architecture.md) · [ADR 0001: Polyglot persistence](docs/adr/0001-polyglot-persistence.md) |
| Data contract, schemas & telemetry | [Data model](docs/data-model.md) · [Telemetry formats](docs/telemetry-formats.md) · [Storage schemas](storage/schemas/README.md) |
| Deployment & operations | [Deployment](docs/deployment.md) · [Security & access control](docs/security.md) |
| Fault injection & evaluation | [Experiments](docs/experiments.md) · [Measurement session runbook](docs/measurement-session.md) |
| Database comparison (E1–E6) | [Benchmarks](docs/benchmarks.md) |
| Project report chapters | [01 Detection](docs/report/01-detection.md) · [02 AI analysis](docs/report/02-ai-analysis.md) · [03 Action engine](docs/report/03-action-engine.md) · [04 Dashboard](docs/report/04-dashboard.md) · [05 Evaluation](docs/report/05-evaluation.md) |
| Demo & presentation | [Live demo script](docs/demo-script.md) · [Dashboard screenshots](docs/report/screenshots/README.md) · [Slides outline](docs/report/slides-outline.md) |

---

## Project Status & Known Limitations

- **Implemented**: End-to-end Kafka ingestion into 4 NoSQL stores, z-score + low-volume detection with baseline exclusion and Redis dedup, 4-store evidence builder + trust scoring + Groq/offline LLM reporting, atomic operator-approved flag rollback with audit trail, 4-page Streamlit dashboard, graph analysis CLI, least-privilege DB security, and E1–E6 benchmark & recovery tooling.
- **In progress**: Full joint measurement session ([runbook](docs/measurement-session.md)) to populate `docs/evaluation.md` and `docs/benchmark-results.md` with full-suite recall, precision, time-to-detect, recovery, and E1–E6 throughput/latency figures.
- **Intentional design trade-offs**: ~10 false alarms/hour on baseline runs (all single-window low/medium-confidence spikes, never eligible for automatic rollback); Neo4j Community lacks per-user RBAC; shared `OPERATOR_PASSWORD` instead of per-user dashboard accounts.

---

## Contributing & Team

- `main` is protected: changes land via pull requests (1 approval, `CODEOWNERS` review, green `ci`).
- Branch naming: `feat/<area>-<topic>`, `fix/`, `docs/`, `chore/`.
- **Squash merge** only with **Conventional Commits** PR titles (`feat:`, `fix:`, `docs:`, `chore:`, etc.).
- Tags: `v0.1-core` (initial end-to-end pipeline), `v0.9-rc2` (pre-measurement release candidate), `v1.0` (final delivery).

| Member | Ownership |
|---|---|
| **Nour** (`@ben-slimene-nour-el-houda`) | Data engineering: Kafka, ingestion consumers, storage & schemas, security/ACLs, experiments, collector config, benchmarks |
| **Yesmine** (`@Yassminefeki`) | Intelligence & UI: anomaly detection, AI analysis, action engine, Streamlit dashboard |
