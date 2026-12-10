# Measurement session runbook (~5 h, one morning)

Ordered commands for running the full evaluation and resilience session. Results feed the generated `docs/evaluation.md` (used in [report chapter 05](report/05-evaluation.md)) and the E6 pipeline benchmark ([benchmarks.md](benchmarks.md)). Record the UTC start and end time of every step in the session log at the bottom.

Shorthands on Yesmine's PC in `sentinel-observability`:

```bash
DEMO_DIR=../opentelemetry-demo
APP="docker compose -f docker-compose.app.yml run --rm --no-deps -v $DEMO_DIR/src/flagd:/flagd detector"
```

## 0. Preconditions (both PCs, 15 minutes before)

- [ ] Both PCs on the target tag (e.g., `v0.9-rc2` or latest `main`): `git fetch --tags && git checkout <tag>`; app images rebuilt on Yesmine's PC: `docker compose -f docker-compose.app.yml up -d --build`.
- [ ] Both PCs on mains power; `tailscale status` shows the other PC `active; direct`.
- [ ] Data node healthy: `./scripts/check-data-node.sh` (Nour), `./scripts/check-from-app-node.sh` (Yesmine, all ports `open`).
- [ ] Demo in minimal mode (`make start-minimal` in the demo: `compose.yaml` + observability + extras carrying `kafka/sentinel`), **restarted the same morning**: after 13 h of running it overloaded the app node (load 27–39, swapping) and caused spurious latency incidents.
- [ ] App node load average below `8` (`uptime`) and swap stable (`free -h`).
- [ ] Every flag off: `$APP python -m experiments.scenarios restore`.
- [ ] Fresh Groq quota: start on a day with no prior analysis (free plan: 200,000 tokens/day, ~60–80 reports).
- [ ] No incident backlog: dashboard → *Incident story* → **Resolve all…** (operator).
- [ ] `AUTO_ROLLBACK` off: `grep AUTO_ROLLBACK .env` shows `false` or unset.
- [ ] Commit hash recorded in the log: `git rev-parse --short HEAD`.

## 1. Warm-up (10 min)

Leave the detector running for 10 minutes on the restarted demo before injecting anything.

## 2. No-fault baseline

```bash
$APP python -m experiments.scenarios run baseline
```

Every incident in this window is counted as a false positive. ([`experiments/scenarios.py`](../experiments/scenarios.py) sets `baseline` to 60 min; agree before starting if running a shorter 30 min `--duration 1800` window — [experiments.md](experiments.md) is the reference.)

## 3. Fault suite, automatic rollback off (~2.2 h)

```bash
$APP python -m experiments.scenarios suite
$APP python -m experiments.scenarios suite --from <scenario>   # resume after an interruption
```

Watch the dashboard (*Overview*, *Incident story*, Live on) and approve nothing: this evaluates detection, AI report quality, and action proposal, while each scenario automatically restores its flag.

## 4. Automatic rollback (2 scenarios)

Confidence-gated automatic rollback executes only when `trust.level == "high"` (≥ 75), `detection_confidence == "high"`, and ≥ 10 calls back the anomaly ([report/03-action-engine.md](report/03-action-engine.md)). Target scenarios: **`cart-failure`** (`error_rate`, `cart` ≈ 43 calls/window on 2026-12-04) and **`product-catalog-lock`** (`p95_ms`, `product-catalog` ≈ 150 calls/window). `checkout` and `payment` average 1.2 calls/window, so `payment-failure` and `payment-unreachable` remain gated and never auto-rollback.

```bash
AUTO_ROLLBACK=true docker compose -f docker-compose.app.yml up -d analyzer
$APP python -m experiments.scenarios run <scenario>
# Verify: disable_feature_flags action is mode=automatic, status=done, and the flag is back to off
docker compose -f docker-compose.app.yml up -d analyzer          # reset AUTO_ROLLBACK back to false
```

## 5. Recovery tests (LLM in offline fallback)

```bash
docker compose -f docker-compose.app.yml -f docker-compose.fallback.yml up -d analyzer
```

Nour runs [`benchmarks/recovery_test.py`](../benchmarks/recovery_test.py) on the data node (`consumer-restart`, `kafka-stop` 60 s, `offline` 120 s; the collector retries Kafka exports for 300 s). Record for each test: what the dashboard shows, whether `detector` and `analyzer` stay up, and time to full pipeline recovery.

## 6. E6 pipeline load (LLM still in offline fallback)

```bash
docker compose -f docker-compose.app.yml --profile bench run --rm k6 run \
  -e DEMO_URL=http://<YESMINE_TS_IP>:8080 --summary-export=/results/e6-demo.json /scripts/e6_pipeline.js
```

Run `10 / 50 / 100` users ([`benchmarks/k6/e6_pipeline.js`](../benchmarks/k6/e6_pipeline.js), Nour runs `benchmarks.pipeline_monitor` simultaneously on the data node). Afterward, restore normal LLM operation:

```bash
docker compose -f docker-compose.app.yml up -d analyzer
```

## 7. Evaluation

```bash
# Data node (or app node with `detector` instead of `metrics-consumer`)
docker compose -f docker-compose.data.yml run --rm --no-deps -v "$PWD:/app" \
  --entrypoint python metrics-consumer -m experiments.evaluation \
  --since <start of step 2> --until <end of step 3> --out benchmarks/results

# Generate docs/evaluation.md and docs/evaluation/time-to-detect.svg
python -m reporting.evaluation_report benchmarks/results/detection-<stamp>.json \
  --commit <hash> --incidents-from-db
```

The evaluation window covers steps 2 and 3 only (steps 4–6 intentionally alter system behavior and are reported separately).

## 8. Cleanup

- [ ] `$APP python -m experiments.scenarios restore`; `$APP python -m experiments.scenarios close` lists no open records.
- [ ] Analyzer restored to normal LLM mode (`docker compose -f docker-compose.app.yml up -d analyzer`).
- [ ] Results committed (`benchmarks/results/`, `docs/evaluation.md`, `docs/evaluation/time-to-detect.svg`).

## Session log

| Step | Start (UTC) | End (UTC) | Notes |
|---|---|---|---|
| Commit | | | |
| Warm-up | | | |
| Baseline | | | |
| Suite | | | |
| Auto rollback | | | |
| Recovery tests | | | |
| E6 | | | |
| Evaluation | | | |
