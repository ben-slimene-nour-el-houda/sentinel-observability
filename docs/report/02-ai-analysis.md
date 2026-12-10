# 02 — AI analysis: evidence package, trust score, and fallback

Implementation: [`analysis/incident_analyzer.py`](../../analysis/incident_analyzer.py), [`analysis/evidence_builder.py`](../../analysis/evidence_builder.py), [`analysis/trust.py`](../../analysis/trust.py), [`analysis/llm_client.py`](../../analysis/llm_client.py).

## Flow

The analyzer polls MongoDB every 20 s and atomically claims the oldest `open` incident (`claim_open_incident`: `open` → `analyzing`, also reclaiming incidents stuck in `analyzing` for > 5 minutes). For each incident it builds a multi-store evidence package, scores observability trust, generates a Markdown report, proposes rule-based actions ([03-action-engine.md](03-action-engine.md)), and writes everything back (`report`, `actions`, `trust`, `detection_confidence`, `llm_model`, `offline_report`). Measured live timings: evidence gathered in **2.0 s**, LLM report returned in **3.3 s**; incidents are typically analyzed 10–20 s after creation.

## Evidence package

All span and log evidence covers the 15 minutes preceding `window_end` (or `created_at`):

| Section | Source | Content (bounded) |
|---|---|---|
| `kpi_history` | MongoDB `service_kpis` | Up to last 30 min of 30 s windows (`calls`, `err_rate`, `p95_ms`) |
| `error_spans` | MongoDB `spans` | 10 most recent `ERROR` spans (`name`, `duration_ms`, `status_message`, `peer`, `trace_id`) |
| `slowest_spans` | MongoDB `spans` | 5 slowest spans |
| `top_error_logs` | Elasticsearch | Top 5 most frequent `ERROR`/`FATAL` log messages (`body.raw`) |
| `recent_logs` | Elasticsearch | 15 most recent `WARN`/`ERROR`/`FATAL` lines |
| `neighbours` | Neo4j | Direct callers and callees with call/error counts |
| `upstream_impact` | Neo4j | Services calling this service within 3 hops (blast radius) |
| `dependencies` | Neo4j | Databases and message brokers it uses |

Each source is queried via `_safe()` independently: if any database is down or refuses access, its section records `{"error": ...}` and analysis continues with the remaining stores (verified with Neo4j stopped, and live when Elasticsearch security was enabled prior to updating app credentials).

## Observability trust score

Before building the prompt, [`analysis/trust.py`](../../analysis/trust.py) scores evidence reliability from `0` to `100` across four `25`-point components:

| Component | Full score (25 pts) when | Lower when |
|---|---|---|
| **Freshness** | Incident raised ≤ 60 s after `window_end` | Detection lagged (`0` pts at ≥ 600 s: stalled pipeline / stale data) |
| **Observations** | 30 KPI windows in the last 15 min **and** ≥ 30 calls in the anomalous window | Sparse windows (gaps, new service) or very low call count |
| **Signals** | Metrics, traces, and logs each returned data | A source returned empty (`0.5`) or errored (`0.0`) |
| **Graph** | Service has Neo4j neighbours (`0.7`) and dependencies or upstream callers (`0.3`) | Unknown to the graph or Neo4j unavailable |

Levels: `high` (≥ 75), `medium` (≥ 50), `low` (< 50). Both the score and human-readable notes (e.g., `"3 calls in the anomalous window"`, `"no logs in the window"`) are stored on the incident, displayed on the dashboard, and injected into the prompt so the LLM lowers its stated confidence when evidence is thin.

A separate **detection confidence** grades the detector signal itself: `zscore` (`|z| ≥ 6` high, `≥ 4` medium, else low), `low_volume` errors (`≥ 80%` error rate high, else medium), and `low_volume_latency` (`medium`).

## Prompt construction

The prompt states the anomaly (`service`, `metric`, `value`, `baseline_mean`, `zscore`, `window_end`), includes the trust score summary, and asks for a concise Markdown report with fixed sections—**Summary**, **Probable root cause** (with confidence), **Impact** (upstream services), and **Recommended actions**—grounded strictly in the provided evidence. Each evidence section is serialized as compact JSON truncated at `2,500` characters, and the total prompt is capped at `14,000` characters (~3,500 tokens) to fit comfortably within Groq's free-tier rate limit (`8,000` tokens/minute for `openai/gpt-oss-120b`).

## Provider abstraction & offline fallback

[`analysis/llm_client.py`](../../analysis/llm_client.py) exposes `generate(prompt) -> str` over a small `LLMProvider` protocol:

- **`OpenAICompatibleProvider`**: standard-library `urllib.request` client (zero extra dependencies) configured by `LLM_API_KEY`, `LLM_MODEL` (`.env.example` sets `openai/gpt-oss-120b`; required when `LLM_API_KEY` is set), and optional `LLM_BASE_URL` (default Groq `https://api.groq.com/openai/v1`). Uses `temperature=0.2`, `max_tokens=1024`, `timeout=30.0 s`.
- **`FallbackProvider`**: zero-network deterministic template built from the anomaly and trust lines of the prompt, always prefixed with `[offline fallback report - <reason>]`.

Fallback triggers automatically when `LLM_API_KEY` is empty or when the remote call fails (HTTP 429 rate limit, 401/403 auth error, timeout, or malformed response). Incidents set `offline_report: true` so the dashboard and evaluation distinguish real AI analyses from fallback reports.

## Live observations (3 December 2026)

- `paymentFailure`: both `payment` and `checkout` reports identified the root cause—`payment` rejecting charges with `"Invalid token"`—and the `checkout` report traced its failures downstream to `payment`.
- Dry run on a `checkout` latency anomaly identified slow `product-catalog` spans present in the evidence.
- A `load-generator` error-rate incident correctly pinpointed failed calls to the `agent` service (absent in minimal mode), prompting exclusion of `load-generator` from detection.

Root-cause accuracy across the full scenario suite is tracked in [05-evaluation.md](05-evaluation.md) (`root_cause_named`).

## Limits

- **Bounded visibility**: causes outside the 15-minute evidence window or uncaptured by the four stores cannot be diagnosed.
- **Non-determinism & calibration**: even at `temperature=0.2`, LLMs vary and can overstate confidence on sparse evidence (mitigated by explicit trust notes in the prompt).
- **External API**: evidence (service names, span names, demo log bodies—no PII) leaves the host when using Groq; production use requires a self-hosted OpenAI-compatible endpoint (`LLM_BASE_URL`) or a DPA.
- **Quota & rate limits**: Groq's free plan (~200k tokens/day, ~8k tokens/min) accommodates a few analyses per minute; incident bursts fall back gracefully to offline reports.
