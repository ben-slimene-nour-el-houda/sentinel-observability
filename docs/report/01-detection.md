# 01 — Detection method and its limits

Implementation: [`detection/detector.py`](../../detection/detector.py), [`detection/baseline.py`](../../detection/baseline.py), [`detection/statistical_methods.py`](../../detection/statistical_methods.py).

## Input

`metrics-consumer` turns the `span_metrics` connector's RED metrics into one 30 s KPI window per service (`service_kpis`). Every 15 s, the detector reads up to 2 hours of windows (`HISTORY_WINDOWS + 1 = 121` windows) per service from Redis (`sentinel:kpi:series:<service>`) and scores each new window once (ignoring services whose newest window ended more than `MAX_WINDOW_AGE_S = 120` s ago).

Per the [data contract](../data-model.md), a missing window means zero traffic, so short gaps are filled with `0` calls before scoring. Any gap longer than `MAX_FILL_GAP_WINDOWS = 30` (15 minutes) is treated as a pipeline outage (PCs off or consumers down): windows before the gap are dropped and the service warms up again (`MIN_SAMPLES = 20` windows = 10 minutes) before scoring resumes. Without this guard, overnight windows kept in Redis turned the night into a zero-traffic baseline and triggered morning request-rate false alarms on every service (16 false alarms in the first no-fault run, 2026-12-04).

## Rules

| Rule | Applies when | Fires when | Method tag |
|---|---|---|---|
| **z-score, error rate** | window has ≥ 5 calls | `z ≥ 3` against the previous hour **and** `error_rate ≥ 5%` | `zscore` |
| **z-score, p95 latency** | window has ≥ 5 calls | `z ≥ 3` (increase only) | `zscore` |
| **z-score, request rate** | always (`min_calls = 0`) | `\|z\| ≥ 3` (increase or drop) | `zscore` |
| **Low-volume errors** | window has `< 5` calls | over the last 5 windows: `≥ 3` errors, `≥ 50%` failed, `≥ 30` percentage points above the service's historical error ratio (with ≥ 10 historical calls), and `> 0` errors in the newest window | `low_volume` |
| **Low-volume latency** | window has `1–4` calls | in `≥ 2` (`confirm`) of the last `4` (`lookback`) windows with traffic (newest included): `p95 ≥ 3 ×` baseline median **and** `≥ 200 ms` above it (requires ≥ 10 baseline windows with traffic) | `low_volume_latency` |

The z-score uses sample mean and standard deviation over the preceding 120 windows (1 h), with a 20-window (10 min) warm-up and per-metric noise floors (`min_sigma`: `0.02` for error rate, `5.0 ms` for p95 latency, `0.2 req/s` for request rate) so a flat baseline does not turn negligible jitter into an extreme z-score.

The low-volume rules exist because most demo services handle only a few calls per 30 s window: on 3 December, 94% of `checkout` windows and 68% of `shipping` windows had `< 5` calls. Latency thresholds can be tuned via `.env`: `DETECTOR_LATENCY_FACTOR`, `DETECTOR_LATENCY_MIN_DELTA_MS`, `DETECTOR_LATENCY_CONFIRM`, and `DETECTOR_LATENCY_LOOKBACK`.

## Keeping the baseline clean

Windows overlapping an active fault-injection experiment (MongoDB `experiments` with a non-empty `flag`, plus `DETECTOR_EXPERIMENT_GRACE_S = 120` s after its end, across all services) or a recent incident on the same service (`DETECTOR_INCIDENT_BEFORE_S = 120` s before `window_start` to `DETECTOR_INCIDENT_AFTER_S = 900` s after `created_at`) are excluded from the baseline ([`detection/baseline.py`](../../detection/baseline.py)). Only baseline history is filtered—the current window being scored is never excluded, otherwise an ongoing fault would hide itself. Without this, a recent fault inflates baseline mean and standard deviation and masks subsequent anomalies (covered by `test_previous_fault_hides_a_new_one_until_it_is_excluded`).

## Deduplication & exclusions

- Each anomaly acquires a Redis lock `incident:dedup:<service>:<metric>` via `SET NX EX 300`, ensuring at most one MongoDB incident per `(service, metric)` every 5 minutes.
- `load-generator` and `frontend-web` are excluded (`EXCLUDED_SERVICES`): `load-generator` carries constant background errors from services disabled in minimal mode, and `frontend-web` flushes browser spans in irregular bursts.

## Measured behaviour (live tests, 3 December 2026)

| Test | Result |
|---|---|
| `paymentFailure = 100%` (before low-volume rule) | `payment` and `checkout` at 100% errors with 1–4 calls/window: **not detected** |
| `paymentFailure = 100%` (with low-volume error rule) | `checkout` detected after **1 min 56 s**, `payment` after **2 min 27 s**; zero false alarms during test |
| `intlShippingSlowdown = 5sec` (low-volume latency rule) | Evaluated in the scenario suite ([05-evaluation.md](05-evaluation.md)) |

## Limits

- **Detection delay floor**: a 30 s window closes after 30 s, is written ~20 s later (`METRICS_GRACE_S`), and the detector polls every 15 s (~50 s floor; low-volume rules add 1–2 windows).
- **Fixed thresholds**: chosen by hand prior to evaluation and intentionally not tuned on the evaluation scenarios.
- **No seasonality**: single rolling 1 h baseline per service (demo traffic is flat, unlike production traffic).
- **Fault propagation**: a failure in `payment` also raises incidents on `checkout`; the detector scores each service independently, while Neo4j evidence and [`analysis/graph_tools.py`](../../analysis/graph_tools.py) rank probable root causes.
- **Blind spots**: excluded services (`load-generator`, `frontend-web`) are not alerted on.
- **Silent services**: a service that stops emitting windows completely has no new window to score; [`analysis/graph_tools.py`](../../analysis/graph_tools.py) (`silent_services`) covers that case via Neo4j.
