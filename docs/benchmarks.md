# Comparative study: benchmarks E1–E6 (D10–D12)

## What is compared

| Exp. | Question | Operation | Databases |
|---|---|---|---|
| E1 | Which store ingests one KPI document fastest? | Write one document | MongoDB, Redis, Neo4j, Elasticsearch |
| E2 | Where should the current state live? | Latest KPI of one service | Redis (hash) vs MongoDB (indexed find, sort, limit 1) |
| E3 | Where should the detector read its baseline? | Last 120 windows of one service | Redis (list range) vs MongoDB (indexed range) |
| E4 | Graph traversal | All services upstream of a node within 3 hops | Neo4j (variable-length path) vs MongoDB (`$graphLookup`) |
| E5 | Log search | Full-text search, all terms must match | Elasticsearch (`match`, `and`) vs MongoDB (`$text`) |
| E6 | Does the pipeline keep up? | Demo load at 10 / 50 / 100 users | Whole pipeline: consumer lag, data freshness |

Data sets (seeded deterministically by [`benchmarks/bench_api.py`](../benchmarks/bench_api.py), `SEED = 42`, identical across databases):

- **E1–E3**: 50 services × 240 KPI windows (12,000 documents).
- **E4**: Layered call graph (6 layers × 40 slots, 3 calls per node, 600 edges, 238 nodes with seed 42).
- **E5**: 50,000 log lines built from a 50-word vocabulary with 5 rare words inserted in 1% of lines.

## Method

- The benchmark API ([`benchmarks/bench_api.py`](../benchmarks/bench_api.py)) runs on the data node (`--profile bench`, port `8090`). API, serialization, and payloads are identical across databases, so observed differences come from the database engines.
- By default (`RUN_ON=data` in [`benchmarks/run_benchmarks.sh`](../benchmarks/run_benchmarks.sh)), `k6` runs on the data node so E1–E5 isolate database latency without Tailscale RTT. Set `RUN_ON=app` to run `k6` from the app node over Tailscale (adds ~1–3 ms direct-link RTT; state this when reporting results and compare databases rather than absolute values). E6 always tests the live cross-node pipeline path.
- Each `(experiment, database)` pair runs at `10`, `50`, and `100` virtual users for `60 s`, with a `15 s` pause between runs. Metrics: throughput (`req/s`), median, p95, and p99 latency, and error rate.
- **Clean conditions**: stop the demo on the app node during E1–E5 (`make stop` in the demo folder) so it does not compete for network or database I/O; stop Kibana; keep the ingestion consumers running (they idle without demo traffic).
- `POST /setup` verifies that both databases return identical results for E4 (`e4_same_result`) and identical hit counts for E5 (`e5_same_count`) before running; if either check is `false`, stop and fix it.

## Running

### 1. Start and seed the benchmark API (data node)

```bash
docker compose -f docker-compose.data.yml --profile bench up -d bench-api
curl -X POST http://$NOUR_TS_IP:8090/setup     # ~1 min; prints sizes and the two checks
```

### 2. Run E1–E5 (data node, demo stopped)

`k6` shares CPU with the databases when `RUN_ON=data`; record `docker stats --no-stream` at each VU level.

```bash
bash benchmarks/run_benchmarks.sh                                    # E1–E5: 36 runs, ~45 min
EXPS="e4" LEVELS="10" DURATION=30s bash benchmarks/run_benchmarks.sh # quick subset
RUN_ON=app bash benchmarks/run_benchmarks.sh                         # from the app node (adds Tailscale RTT)
```

### 3. Run E6 (with the demo running)

```bash
# Data node: record Kafka lag and data freshness for 20 minutes
docker compose -f docker-compose.data.yml run --rm --no-deps \
  -v "$PWD/benchmarks:/app/benchmarks" --entrypoint python metrics-consumer \
  -m benchmarks.pipeline_monitor --minutes 20

# App node, at the same time: 10 -> 50 -> 100 users, 5 min each (~18 min total)
docker compose -f docker-compose.app.yml --profile bench run --rm k6 run \
  -e DEMO_URL=http://$YESMINE_TS_IP:8080 --summary-export=/results/e6-demo.json /scripts/e6_pipeline.js
```

Run `docker stats --no-stream` on the data node at each VU level and record resource usage.

### 4. Generate report & clean up

Copy the E6 monitor CSV (`e6-monitor-*.csv`) from the data node into `benchmarks/results/` first, then build `docs/benchmark-results.md` ([`benchmarks/report.py`](../benchmarks/report.py)):

```bash
python -m benchmarks.report --out docs/benchmark-results.md
```

Clean up benchmark data and stop `bench-api`:

```bash
curl -X POST http://$NOUR_TS_IP:8090/reset
docker compose -f docker-compose.data.yml --profile bench stop bench-api
```

For pipeline fault-recovery testing (`consumer-restart`, `kafka-stop`, `offline`), see [`benchmarks/recovery_test.py`](../benchmarks/recovery_test.py).

## Reading the results

- **E2 / E3**: should favour Redis (in-memory, $O(1)$ hash / $O(N)$ list range), though properly indexed MongoDB stays close at low load—the key question is whether maintaining a second store is justified at target scale.
- **E4**: illustrates the cost of `$graphLookup` as traversal depth and fan-out grow; repeat with `depth=5` to amplify the divergence.
- **E5**: compares Elasticsearch's inverted index + BM25 against MongoDB's `$text` index on the same 50k-line corpus.
- **E6**: passes if consumer lag returns to `0` within a minute at each VU level and KPI freshness stays under ~60 s (one 30 s window + 20 s grace).
