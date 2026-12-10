# 05 — Evaluation

> **Status: method and tooling complete; full-session numbers pending.** Entries marked *pending* will be populated from the joint measurement session ([measurement-session.md](../measurement-session.md)) via `docs/evaluation.md`, generated directly from `benchmarks/results/` with the measured commit hash rather than edited by hand.

## Research questions

1. Does Sentinel detect injected faults, and how fast? (*recall*, *time to detect*)
2. How many raised incidents are false alarms? (*precision*, *false positives during a no-fault baseline*)
3. Does the AI report name the correct root-cause service? (*root cause named*)
4. Does the action engine propose the right remediation? (*remediation proposed*)
5. Does the ingestion pipeline recover cleanly from component or network failures? (*recovery tests*)

## Method

- Faults are injected via the demo's `flagd` configuration by [`experiments/scenarios.py`](../../experiments/scenarios.py); each run records its flag, target service, `also_affected` services, and UTC `[start, end]` bounds in MongoDB `experiments` as ground truth.
- [`experiments/evaluation.py`](../../experiments/evaluation.py) matches incidents against fault windows `[start, end + 120 s]`:
  - **Detected**: an incident raised on `target_service` or `also_affected` inside the window.
  - **Time to detect**: `first_matching_incident.created_at - experiment.start`.
  - **False positive**: an incident outside every fault window (including the baseline period).
  - **Root cause named**: a non-fallback LLM report on a matching incident names `target_service` in its root-cause section (`names_service`).
  - **Remediation proposed**: a matching incident proposes `disable_feature_flags` for the injected flag (`proposes_flag_rollback`).
- **Experimental hygiene**: 10-minute detector warm-up, one scenario at a time, 10-minute cooldown between scenarios (plus baseline exclusions in [`detection/baseline.py`](../../detection/baseline.py)), both PCs on mains power, and commit hash recorded. Thresholds were frozen prior to evaluation and are not tuned on the scenario suite.

## Results

| Metric | Value |
|---|---|
| Faults detected (recall) | *pending* |
| Precision over incidents | *pending* |
| False positives during the no-fault baseline | *pending* |
| Mean time to detect | *pending* |
| Root cause named by the LLM report | *pending* |
| Correct remediation proposed | *pending* |

Once the session finishes, generate `docs/evaluation.md` and `docs/evaluation/time-to-detect.svg` from the recorded run (never written by hand):

```bash
# 1. Compute detection metrics (data node, or app node with `detector` instead of `metrics-consumer`)
docker compose -f docker-compose.data.yml run --rm --no-deps -v "$PWD:/app" \
  --entrypoint python metrics-consumer -m experiments.evaluation \
  --since <session start> --until <session end> --out benchmarks/results

# 2. Generate docs/evaluation.md and SVG chart
python -m reporting.evaluation_report benchmarks/results/detection-<stamp>.json \
  --commit <hash> --incidents-from-db
```

With `--incidents-from-db`, [`reporting/evaluation_report.py`](../../reporting/evaluation_report.py) counts real LLM reports vs. offline fallbacks (and fallback reasons such as Groq rate limits), requires a non-empty `--commit` and non-empty experiments list, and plots per-scenario time to detect sorted fastest-first.

## Pre-evaluation development checks (3 December 2026)

Single-fault checks conducted during development (not the full evaluation suite):

| Test | Result |
|---|---|
| `paymentFailure = 100%` (z-score only) | Not detected (1–4 calls/window) |
| `paymentFailure = 100%` (with low-volume error rule) | `checkout` **1 min 56 s**, `payment` **2 min 27 s**; both reports named `payment` (`"Invalid token"`); 0 false alarms |
| Approved `disable_feature_flags` | Flag switched `off` **2 s** after operator approval |
| Least-privilege accounts (Gate G1) | 17/17 permission checks passed ([`tests/integration/test_security.py`](../../tests/integration/test_security.py)) |

## Gate G2 end-to-end smoke test (`v0.9-rc`, 3 December 2026)

Pre-measurement verification on commit `09c6130` (excluded from final evaluation numbers):

| Step | Result |
|---|---|
| Demo and app stack restarted | 21:41 UTC; 3 consumers with active heartbeats, data node reachable |
| 10-minute warm-up | 3 cold-start latency incidents at 21:47 (`ad`, `cart`, `flagd`) against pre-restart baseline |
| `paymentFailure` → `100%` | 21:52:59 UTC |
| Detection | `checkout` after **97 s** (low-volume error rule), `payment` after ~3 min |
| Trust & confidence | Trust `90/100` (`high`, `"6 calls in the anomalous window"`); detection confidence `medium` |
| Actions | `notify`, `annotate` automatic; `disable_feature_flags` proposed for operator |
| AI report | Offline fallback triggered (Groq daily token quota exhausted) |
| Approval → rollback | Flag switched `off` **11 s** after approval (`operator:smoke-test`); full `audit` trail (`proposed` → `approved` → `executing` → `done`) |
| Recovery | `checkout` returned to 0% errors from the next window |

Operational lessons applied to [measurement-session.md](../measurement-session.md):

- **LLM quota**: Groq's free tier allows ~200,000 tokens/day (~60–80 reports at 2,000–3,500 tokens each). Start the measurement session on a fresh daily quota with zero incident backlog.
- **App node CPU load**: Running the full demo stack pushed the 8-thread / 15 GB app node to load average 27–39 with swapping, causing spurious latency incidents (`frontend` p95 `7–12 s`). Always run the demo in minimal mode (`make start-minimal`) and verify load average `< 8` before starting baseline runs.

## Threats to validity

- **Synthetic traffic**: Demo load is steady and low-volume; production services exhibit seasonality and higher concurrency.
- **Single run per scenario**: No variance/confidence intervals unless the 9-scenario suite is repeated across multiple runs.
- **Heuristic root-cause metric**: `names_service()` checks for the target service name in the root-cause section; a report could name the service incidentally or describe the cause without naming it.
- **LLM non-determinism & rate limits**: Output varies slightly across runs (`temperature=0.2`), and quota exhaustion degrades to offline fallbacks (tracked separately).
- **Host contention**: High CPU load on the app node manifests directly as real telemetry latency and would inflate baseline false positives if unchecked.
