# 03 — Action engine and human in the loop

Implementation: [`analysis/actions.py`](../../analysis/actions.py), [`analysis/flags.py`](../../analysis/flags.py), [`analysis/trust.py`](../../analysis/trust.py), [`storage/mongodb.py`](../../storage/mongodb.py).

## Rule-based proposals

After generating the report, the analyzer proposes actions from deterministic rules in `propose_actions()`. The LLM report is attached for context (`annotate`) and **never parsed**, preventing hallucinated or injected text from triggering remediations:

| Action kind | Mode | Trigger condition |
|---|---|---|
| `notify` | `automatic` | Every incident (pushes & publishes to Redis `sentinel:notifications`, 200-item cap, 24 h TTL) |
| `annotate` | `automatic` | Every incident (marks report attached) |
| `disable_feature_flags` | `operator` (`automatic` only when `AUTO_ROLLBACK=true` & gates pass) | At least one related demo fault flag in `SERVICE_FLAGS` ([`analysis/flags.py`](../../analysis/flags.py)) is active |
| `check_recent_changes` | `operator` | `error_rate` anomaly with no related fault flag active |
| `restart_service` | `operator` | `error_rate` anomaly |
| `scale_out`, `check_downstream` | `operator` | `p95_ms` latency anomaly |
| `check_upstream_traffic` | `operator` | `request_rate` anomaly |

Only `notify`, `annotate`, and `disable_feature_flags` execute real side effects; operational actions (`restart_service`, `scale_out`, `check_*`) serve as operator guidance and resolve to `manual` if approved, because app containers intentionally lack Docker socket access.

## Life cycle & atomicity

Every proposed action receives a 12-hex-character `id` and moves strictly along:

```text
proposed ──(operator)──▶ approved ──(analyzer)──▶ executing ──▶ done | manual | failed
    └─────(operator)──▶ rejected
```

Automatic actions execute during `analyze()` while the analyzer holds the claimed incident. Every subsequent step uses an atomic conditional MongoDB array update (`decide_action`, `claim_approved_action`, `finish_action` in [`storage/mongodb.py`](../../storage/mongodb.py)) keyed on `(incident_id, action_id, from_status)`:

- Two operators clicking **Approve** and **Reject** concurrently: strictly one wins; the other is notified.
- Multiple analyzer instances polling concurrently: each approved action is claimed and executed at most once.
- Single-action transitions never overwrite sibling actions on the same incident.

Every transition appends an `action.transition` event to MongoDB `audit` recording `actor` (`operator:<name>` or `analyzer`), `from`, and `to`.

## Feature-flag rollback

`disable_feature_flags` updates the demo's `demo.flagd.json` file in place (preserving its inode so `flagd`'s file watcher reloads it within ~1 s). It is proposed only when a mapped flag for the affected service is currently non-`off`.

Live test (3 Dec 2026): `paymentFailure` enabled → `checkout` incident raised 2 min 38 s later → operator clicked **Approve** on dashboard → flag switched to `off` **2 s** later (`result: "switched off: paymentFailure (was 100%)"`).

## Confidence-gated automatic rollback (off by default)

When `AUTO_ROLLBACK=true` is passed to `analyzer` ([`docker-compose.app.yml`](../../docker-compose.app.yml)), `disable_feature_flags` switches to `mode="automatic"` **only** when all three conditions in `trust.allows_auto_rollback()` hold:

1. **Observability trust score** is `high` (`score ≥ 75`).
2. **Detection confidence** is `high` (`zscore` with `|z| ≥ 6`, or `low_volume` error rule with `≥ 80%` errors).
3. **Traffic volume** behind the anomaly is at least `AUTO_ROLLBACK_MIN_CALLS = 10` calls (added after reviewing low-traffic services like `payment` at 1–2 calls/window, where a few failed calls can produce `z ≥ 6`).

All other actions remain `operator`-gated; restarts and scaling are never automatic. `AUTO_ROLLBACK` defaults to `false` so live demos and evaluation runs require explicit human approval.

## Human in the loop

By default, every dashboard visitor is a read-only `viewer`. Only an authenticated operator (name + shared `OPERATOR_PASSWORD` via [`dashboard/auth.py`](../../dashboard/auth.py)) sees **Approve**, **Reject**, **Mark resolved**, and **Resolve all…**; five consecutive wrong passwords lock login for 30 s.

## Limits

- Single shared `OPERATOR_PASSWORD` (no individual user accounts or two-person approval).
- `disable_feature_flags` targets the demo's `flagd` JSON file; production deployments would integrate with a feature-flag API or GitOps rollback.
- An action left in `executing` if `analyzer` crashes mid-execution is not automatically reclaimed (unlike `analyzing` incidents).
- Auto-rollback thresholds (`trust ≥ 75`, `z ≥ 6` or `≥ 80%` errors, `≥ 10` calls) are conservative design choices, not empirically tuned.
