# Sentinel

[![CI](https://img.shields.io/github/actions/workflow/status/Yassminefeki/sentinel-observability/ci.yml?branch=main&style=flat-square&label=CI&logo=github)](https://github.com/Yassminefeki/sentinel-observability/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Ruff](https://img.shields.io/badge/Code%20Style-Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)
![OpenTelemetry](https://img.shields.io/badge/Telemetry-OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Streaming-Kafka%204.0-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Sentinel is a polyglot NoSQL observability platform that monitors a running microservice shop, detects anomalies from live telemetry, explains root causes using evidence across four databases, and proposes one-click operator remediations.**

Built as an academic NoSQL observability project around the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) (~15 microservices).

---

## Contents

- [Why Polyglot Persistence](#why-polyglot-persistence)
- [Architecture](#architecture)
- [How Sentinel Works](#how-sentinel-works)
- [Tools & Tech Stack](#tools--tech-stack)
- [Quick Start](#quick-start)
- [Local Development & CLI Tools](#local-development--cli-tools)
- [Repository Layout](#repository-layout)
- [Documentation](#documentation)
- [Status, Limits & Team](#status-limits--team)

---

## Why Polyglot Persistence

Telemetry signals have different read/write shapes, so Sentinel routes each signal through Apache Kafka to the NoSQL engine that fits its access pattern:

| Signal / Workload | Store | Why this database |
|---|---|---|
| Live service state & 2 h KPI series | **Redis** | In-memory hash/list reads every 15 s by the detector, pub/sub on closed windows, `SET NX EX` dedup locks |
| KPI history, spans, incidents, experiments, audit | **MongoDB** | Flexible documents, compound & TTL indexes, atomic single-action state transitions |
| Service call graph & infrastructure dependencies | **Neo4j** | Variable-length path traversal for blast radius, silent services, and root-cause ranking |
| Application logs | **Elasticsearch** | Full-text search and `terms` aggregations over error messages |

Design rationale: [ADR 0001](docs/adr/0001-polyglot-persistence.md) · Database comparison study: [Benchmarks E1–E6](docs/benchmarks.md).

![Dashboard overview during an injected payment fault](docs/report/screenshots/01-overview-fault.png)

---

## Architecture

Sentinel follows a five-stage loop across two **Tailscale**-connected nodes—the **App Node** (shop, detector, analyzer, dashboard) and the **Data Node** (Kafka, consumers, and four specialized NoSQL stores):

```mermaid
flowchart TB
    subgraph Pipeline["End-to-End Observability Loop"]
        direction LR
        C["Collect\nOpenTelemetry Demo"] --> T["Transport\nApache Kafka"] --> S["Store\n4 NoSQL databases"] --> D["Detect + Explain\nz-score + LLM"] --> A["Act\nHuman approves"]
    end

    S -.-> Q1(["What happened over time?"])
    S -.-> Q2(["What is happening now?"])
    S -.-> Q3(["Who depends on whom?"])
    S -.-> Q4(["What do the logs say?"])

    Q1 --> M[("MongoDB\ndocument")]
    Q2 --> R[("Redis\nkey-value")]
    Q3 --> N[("Neo4j\ngraph")]
    Q4 --> E[("Elasticsearch\nsearch engine")]

    style C fill:#f8fafc,stroke:#64748b,stroke-width:2px,color:#0f172a
    style T fill:#fefce8,stroke:#ca8a04,stroke-width:2px,color:#0f172a
    style S fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#0f172a
    style D fill:#faf5ff,stroke:#9333ea,stroke-width:2px,color:#0f172a
    style A fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#0f172a

    style M fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#0f172a
    style R fill:#fef2f2,stroke:#dc2626,stroke-width:2px,color:#0f172a
    style N fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#0f172a
    style E fill:#fefce8,stroke:#ca8a04,stroke-width:2px,color:#0f172a
```

- **Two-node isolation**: All ports bind strictly to each host's Tailscale IP (`BIND_IP`) and are restricted by [Tailscale ACLs](infra/tailscale/acl.hujson); nothing is exposed to the public internet.
- **Detailed topology, ports & resilience**: [Architecture](docs/architecture.md) · [Data contract](docs/data-model.md).

---

## How Sentinel Works

1. **Ingest** ([`ingestion/`](ingestion/)) — Three independent Kafka consumers read OTLP/JSON batches (`otel.metrics`, `otel.traces`, `otel.logs`), aggregate 30 s KPI windows, store spans, update the Neo4j service/dependency graph every 10 s, and index daily logs in Elasticsearch.
2. **Detect** ([`detection/`](detection/)) — Every 15 s, the detector reads each service's 2 h series from Redis and scores new 30 s windows against the preceding hour using:
   - **Z-score rules** (`error_rate`, `p95_ms`, `request_rate`) with a 10-minute warm-up and noise floors for services with ≥ 5 calls/window.
   - **Low-volume rules** (`low_volume` errors and `low_volume_latency`) for sparse services with `< 5` calls/window.
   - **Baseline hygiene & dedup**: excludes active experiment and recent incident windows ([`detection/baseline.py`](detection/baseline.py)) and deduplicates alerts for 5 min with Redis `SET NX EX`. See [01 Detection](docs/report/01-detection.md).
3. **Analyze** ([`analysis/`](analysis/)) — The analyzer atomically claims `open` incidents (`open` → `analyzing`), gathers bounded evidence across all four databases ([`analysis/evidence_builder.py`](analysis/evidence_builder.py)), computes a `0–100` **observability trust score** ([`analysis/trust.py`](analysis/trust.py)), and requests a structured Markdown report (*Facts*, *Probable root cause*, *Impact*, *Recommended actions*). Without `LLM_API_KEY`—or on timeout/rate limit—it generates a deterministic offline fallback report ([`analysis/llm_client.py`](analysis/llm_client.py)). See [02 AI analysis](docs/report/02-ai-analysis.md).
4. **Act** ([`analysis/actions.py`](analysis/actions.py)) — Fixed rules (never parsed LLM text) propose actions: `notify` and `annotate` run automatically, while `disable_feature_flags` edits the demo's `demo.flagd.json` in place only after an operator clicks **Approve** (unless `AUTO_ROLLBACK=true` and high-trust/high-confidence/≥10-call gates pass). Every state change (`proposed` → `approved` → `executing` → `done`/`manual`/`failed`, or `rejected`) is an atomic MongoDB update recorded in `audit`. See [03 Action engine](docs/report/03-action-engine.md).
5. **Operate** ([`dashboard/`](dashboard/)) — A 4-page Streamlit app (`Overview`, `Incident story`, `Services`, `Dependency graph`) with 10 s live refresh, presentation **Demo mode** (`?demo=1`), role-based operator login, database-badged evidence, and interactive *What if this service fails?* blast-radius analysis ([`analysis/graph_tools.py`](analysis/graph_tools.py)). See [04 Dashboard](docs/report/04-dashboard.md) and [screenshots](docs/report/screenshots/README.md).

> **Measured end-to-end rehearsal** (`paymentFailure`, 4 Dec 2026): fault detected in **86 s** → AI report & actions ready **21 s** later → rollback applied **19 s** after operator approval → service recovered **57 s** after that.

---

## Tools & Tech Stack

### Core Runtime & Streaming

| Tool | Version / Package | Role in Sentinel |
|---|---|---|
| **Python** | `3.12` (`python:3.12.16-slim`) | Shared runtime for consumers, detector, analyzer, dashboard, and CLI tooling |
| **Apache Kafka (KRaft)** | `apache/kafka:4.0.0` · `confluent-kafka==2.16.2` | Single-broker event bus decoupling telemetry export from storage (`otel.metrics`, `otel.traces`, `otel.logs`) |
| **OpenTelemetry Demo** | Commit `f03539f3` (`collector-contrib 0.166.0`) | Target microservice shop, `span_metrics` RED connector, OTLP/JSON Kafka exporter, and `flagd` fault flags |

### Polyglot Storage Layer

| Database | Container Image | Python Driver | Role in Sentinel |
|---|---|---|---|
| **MongoDB** | `mongo:7.0.48` | `pymongo==4.20.2` | `service_kpis`, `metric_windows`, `spans` (TTL), `incidents`, `experiments`, `audit` |
| **Redis** | `redis:7.4.12` | `redis==8.2.0` | Latest KPI hashes, 2 h rolling series, `sentinel:kpi` pub/sub, heartbeats, dedup locks, notifications |
| **Neo4j** | `neo4j:5.26.27-community` | `neo4j==6.4.1` | Service `:CALLS` & dependency `:USES` topology, upstream blast radius, root-cause ranking |
| **Elasticsearch & Kibana** | `8.15.0` | `elasticsearch==8.19.3` | Daily `sentinel-logs-YYYY.MM.DD` indices, error aggregations, optional log UI (`--profile kibana`) |

### AI, Dashboard & Visualization

| Tool | Version / Package | Role in Sentinel |
|---|---|---|
| **OpenAI-compatible LLM / Groq** | Python stdlib `urllib.request` (default: `openai/gpt-oss-120b`) | Root-cause & impact report generation with automatic deterministic offline fallback |
| **Streamlit** | `streamlit==1.68.0` | 4-page live observability & incident-response web UI (`dashboard/app.py`) |
| **Pandas & Altair** | `pandas==3.1.2` (Altair via Streamlit) | Time-series KPI charts with shaded incident periods and evidence tables |
| **Graphviz & SVG** | `st.graphviz_chart` & stdlib SVG | Interactive dependency/blast-radius graph and evaluation time-to-detect charts |

### Benchmarking, Testing, Security & CI

| Tool | Version / Package | Role in Sentinel |
|---|---|---|
| **FastAPI & Uvicorn** | `fastapi==0.165.1` · `uvicorn==0.55.0` | Benchmark HTTP API (`benchmarks/bench_api.py`) for E1–E5 cross-store comparisons |
| **Grafana k6** | `grafana/k6:2.4.0` | Load generator for E1–E5 database benchmarks, E6 pipeline load, and smoke tests |
| **pytest & mongomock** | `pytest==9.2.0` · `mongomock==4.3.0` | `221` offline unit tests + live integration (`SENTINEL_INTEGRATION=1`) & RBAC tests (`SENTINEL_SECURITY=1`) |
| **Ruff** | `ruff==0.17.6` | Linting (`E`, `F`, `W`, `I`, `B`, `UP`) and code formatting enforced in CI |
| **Docker Compose & Tailscale** | Compose v2 · Tailscale WireGuard | Two-node container orchestration, health-ordered startup, ACLs, and encrypted cross-node links |
| **GitHub Actions** | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Runs `ruff check`, `ruff format --check`, `pytest tests/unit`, and `docker compose config -q` on PRs |

---

## Quick Start

### Prerequisites

- Docker Engine with Docker Compose v2
- Tailscale installed on both PCs (same tailnet)
- Python 3.12 (for local development and unit tests)
- **App node only**: a clone of [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) pinned to `git checkout f03539f3`

### 1. Data node (Nour's PC)

```bash
sudo ./scripts/host-prep.sh   # once: sets vm.max_map_count for ES & orders Docker after Tailscale
cp .env.example .env          # set NOUR_TS_IP, BIND_IP=<Nour's Tailscale IP>, and passwords
./scripts/data-node.sh up     # preflight checks, builds & starts stack, waits for health, verifies
```

Manual equivalent and diagnostic helpers:

```bash
docker compose -f docker-compose.data.yml up -d --build
./scripts/check-data-node.sh                                            # full health, lag & row-count check
./scripts/check-data-node.sh peek                                       # print 1 raw message per Kafka topic
docker compose -f docker-compose.data.yml --profile kibana up -d kibana # optional Kibana UI on :5601
```

Health checks sequence startup automatically: `kafka` healthy → `kafka-init` creates topics → `db-users` applies least-privilege accounts (when configured) → consumers start (1–2 min on first boot). From the app node, verify Tailscale reachability with `./scripts/check-from-app-node.sh`.

### 2. App node (Yesmine's PC)

1. Copy [`config/otel-collector/otelcol-config-extras.yml`](config/otel-collector/otelcol-config-extras.yml) (for `make start-minimal`) or [`otelcol-config-extras.noo11y.yml`](config/otel-collector/otelcol-config-extras.noo11y.yml) (for `make start-minimal-noo11y`) into the demo repo as `src/otel-collector/otelcol-config-extras.yml`.
2. Update `exporters.kafka/sentinel.brokers` to `["<NOUR_TS_IP>:9092"]` (read the pipeline-merge comments at the top of that file).
3. Configure `.env` and start Sentinel's app stack:

```bash
cp .env.example .env          # set NOUR_TS_IP, YESMINE_TS_IP, BIND_IP=<Yesmine's Tailscale IP>, passwords
docker compose -f docker-compose.app.yml up -d --build
```

Open the dashboard at `http://<YESMINE_TS_IP>:8501`. Note that the detector needs **10 minutes** of traffic per service (20 windows) to warm up its baseline.

**Key `.env` variables** (see [`.env.example`](.env.example)):

| Variable | Effect |
|---|---|
| `LLM_API_KEY` | OpenAI-compatible API key (e.g. Groq `gsk_...`). Leave empty for offline fallback reports. |
| `LLM_MODEL` / `LLM_BASE_URL` | Model ID (`.env.example` sets `openai/gpt-oss-120b`) and endpoint (defaults to Groq). |
| `OPERATOR_PASSWORD` | Unlocks **Approve**, **Reject**, and **Mark resolved** in the dashboard sidebar; empty = read-only. |
| `AUTO_ROLLBACK` | `false` by default (human approval required); `true` enables confidence-gated flag rollback. |
| `DEMO_FLAGD_DIR` | Path to the demo's `src/flagd` folder (default `../opentelemetry-demo/src/flagd`). |

**Optional modes on the app node**:

```bash
# Force offline LLM fallback (saves Groq quota during load or recovery tests)
docker compose -f docker-compose.app.yml -f docker-compose.fallback.yml up -d analyzer

# Standalone local DBs (MongoDB, Redis, Neo4j only — no Kafka/Elasticsearch; uncomment standalone URIs in .env first)
docker compose -f docker-compose.app.yml --profile standalone up -d
```

---

## Local Development & CLI Tools

### Local setup & tests

```bash
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
ruff check . && ruff format --check . && pytest tests/unit
```

- **Unit tests** (`tests/unit/`): `221` tests, zero database dependencies (`mongomock` and in-memory fakes).
- **Integration & security tests** (`tests/integration/`): run against the live data node with `SENTINEL_INTEGRATION=1` or `SENTINEL_SECURITY=1` ([Deployment](docs/deployment.md), [Security](docs/security.md)).

### Built-in CLI utilities

| Task | Command |
|---|---|
| Graph analysis (*what-if*, silent services, root causes) | `python -m analysis.graph_tools {what-if <svc> \| silent \| root-causes}` |
| Fault-injection scenarios | `python -m experiments.scenarios {list \| run <name> \| suite \| restore}` |
| Detection & root-cause evaluation | `python -m experiments.evaluation --hours 4 --out benchmarks/results` |
| Generate evaluation report & SVG chart | `python -m reporting.evaluation_report <json> --commit <hash> --incidents-from-db` |
| Least-privilege credential setup | `python3 scripts/credentials.py {status \| generate \| app-file}` |
| Database benchmarks E1–E5 & report | `bash benchmarks/run_benchmarks.sh` → `python -m benchmarks.report` |
| Pipeline fault-recovery tests | `python benchmarks/recovery_test.py {check \| consumer-restart \| kafka-stop \| offline}` |

---

## Repository Layout

```text
.github/                 CI workflow, PR/issue templates, CODEOWNERS
analysis/                Evidence builder, trust score, LLM client, analyzer, action engine, graph tools
benchmarks/              FastAPI benchmark API, k6 scripts (E1–E6), pipeline monitor, recovery & report tools
common/                  Environment configuration (config.py) and startup connectivity checks (connectivity.py)
config/otel-collector/   OTel Collector pipeline overrides for the OpenTelemetry Demo
dashboard/               Streamlit web app (app.py, auth.py, pipeline.py, story.py, view.py)
detection/               Z-score & low-volume detector, baseline exclusions, statistical primitives
docs/                    Architecture, data model, deployment, security, benchmarks, experiments, ADRs, report
experiments/             Flagd fault-injection scenarios and precision/recall/TTD evaluator
infra/                   Redis ACL startup script and Tailscale ACL policy
ingestion/               Kafka runner and metrics, traces, and logs consumers
reporting/               Evaluation Markdown and SVG chart generator
scripts/                 Data-node lifecycle, health checks, host prep, credential manager, synthetic telemetry
storage/                 MongoDB, Redis, Neo4j, Elasticsearch clients, access control, and JSON schemas
tests/                   Unit tests (221 tests) and data-node integration/security tests
```

---

## Documentation

| Category | Documents |
|---|---|
| **Architecture & Decisions** | [Architecture](docs/architecture.md) · [ADR 0001: Polyglot persistence](docs/adr/0001-polyglot-persistence.md) |
| **Data & Schemas** | [Data model](docs/data-model.md) · [Telemetry formats](docs/telemetry-formats.md) · [Storage schemas](storage/schemas/README.md) |
| **Operations & Security** | [Deployment](docs/deployment.md) · [Security & access control](docs/security.md) |
| **Evaluation & Benchmarks** | [Experiments](docs/experiments.md) · [Measurement session runbook](docs/measurement-session.md) · [Benchmarks E1–E6](docs/benchmarks.md) |
| **Report Chapters** | [01 Detection](docs/report/01-detection.md) · [02 AI analysis](docs/report/02-ai-analysis.md) · [03 Action engine](docs/report/03-action-engine.md) · [04 Dashboard](docs/report/04-dashboard.md) · [05 Evaluation](docs/report/05-evaluation.md) |
| **Demo & Presentation** | [Live demo script](docs/demo-script.md) · [Dashboard screenshots](docs/report/screenshots/README.md) · [Slides outline](docs/report/slides-outline.md) |

---

## Status, Limits & Team

- **Implemented**: End-to-end Kafka ingestion into 4 NoSQL stores, z-score + low-volume detection with baseline exclusion and Redis dedup, 4-store evidence builder + trust score + Groq/offline LLM reports, atomic operator-approved flag rollback with audit trail, 4-page Streamlit dashboard, graph analysis CLI, least-privilege DB security, and E1–E6 benchmark & recovery tooling.
- **In progress**: Full joint measurement session ([runbook](docs/measurement-session.md)) to populate `docs/evaluation.md` and `docs/benchmark-results.md`.
- **Known trade-offs**: ~10 false alarms/hour on baseline runs (single-window low/medium-confidence spikes, ineligible for automatic rollback); Neo4j Community lacks per-user RBAC; shared `OPERATOR_PASSWORD` instead of per-user dashboard accounts.
- **Workflow**: Protected `main` branch (`CODEOWNERS`, 1 approval, green CI), `feat/`/`fix/`/`docs/`/`chore/` branches, squash merges with Conventional Commits (`v0.1-core`, `v0.9-rc2`, `v1.0`).

| Member | Ownership |
|---|---|
| **Nour** (`@ben-slimene-nour-el-houda`) | Data engineering: Kafka, ingestion consumers, storage & schemas, security/ACLs, experiments, collector config, benchmarks |
| **Yesmine** (`@Yassminefeki`) | Intelligence & UI: anomaly detection, AI analysis, action engine, Streamlit dashboard |
