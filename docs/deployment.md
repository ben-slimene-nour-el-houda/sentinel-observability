# Deployment

## Data node (Nour's PC)

### Once per machine

1. Tailscale up, machine named `nour-pc`, key expiry disabled; apply access rules from [`infra/tailscale/acl.hujson`](../infra/tailscale/acl.hujson).
2. Run [`scripts/host-prep.sh`](../scripts/host-prep.sh) with `sudo`: sets `vm.max_map_count=262144` (required by Elasticsearch), `net.ipv4.ip_nonlocal_bind=1`, and configures `docker.service` to start after `tailscaled`.
3. `cp .env.example .env`: set `NOUR_TS_IP`, `BIND_IP` (the Tailscale IP on Linux, or `0.0.0.0` on Docker Desktop), passwords, and `MONGO_ROOT_USERNAME`. The app node must use matching database usernames and passwords (see [security.md](security.md)).

### Start, check, stop

One command ([`scripts/data-node.sh`](../scripts/data-node.sh)) runs preflight checks, starts the stack, waits until every core service is healthy, and runs the full verification check (exit code `0` only if everything passes):

```bash
./scripts/data-node.sh up        # also: verify | status | stop
```

Equivalent manual commands:

```bash
docker compose -f docker-compose.data.yml up -d --build
./scripts/check-data-node.sh          # containers, ports, offsets, lag, heartbeats, counts, memory;
                                      # ends with RESULT: OK or RESULT: <n> problem(s) (exit 1)
./scripts/check-data-node.sh peek     # print one raw message per Kafka topic
docker compose -f docker-compose.data.yml logs -f --since 5m metrics-consumer traces-consumer logs-consumer
docker compose -f docker-compose.data.yml stop    # keeps everything; `down` preserves volumes too
```

Startup order (enforced by Compose health checks): `kafka` healthy → `kafka-init` creates topics → `db-users` applies access control (no-op until configured in `.env`) → consumers start once their databases are healthy. First boot takes 1–2 minutes.

| Optional service | Command / URL |
|---|---|
| Kibana | `docker compose -f docker-compose.data.yml --profile kibana up -d kibana` → `http://<NOUR_TS_IP>:5601` |
| Benchmark API | `docker compose -f docker-compose.data.yml --profile bench up -d bench-api` ([benchmarks.md](benchmarks.md)) |
| Neo4j Browser | `http://<NOUR_TS_IP>:7474` (user `neo4j`) |

### Testing the data node

```bash
# 2 minutes of synthetic st-* traffic through the Tailscale address (tests the EXTERNAL listener)
docker compose -f docker-compose.data.yml run --rm --no-deps \
  -v "$PWD/scripts:/app/scripts:ro" -e KAFKA_BOOTSTRAP_SERVERS=$NOUR_TS_IP:9092 \
  --entrypoint python metrics-consumer scripts/send_test_telemetry.py --rounds 8

# Clean up synthetic test data
docker compose -f docker-compose.data.yml run --rm --no-deps \
  -v "$PWD/scripts:/app/scripts:ro" --entrypoint python metrics-consumer \
  scripts/send_test_telemetry.py --cleanup

# Integration tests (send, wait, check all four databases, clean up): ~3 minutes
docker compose -f docker-compose.data.yml run --rm --no-deps -v "$PWD:/app" \
  -e SENTINEL_INTEGRATION=1 --entrypoint python metrics-consumer -m pytest -q tests/integration
```

### Sizing (measured with the demo in minimal mode, 3 Dec 2026)

| Data | Rate | Retention | Steady size |
|---|---|---|---|
| Spans (MongoDB) | ~2,700/min, ~4.5 MB/min uncompressed | 6 h (`SPAN_TTL_HOURS`) | ~1 M spans, ~1.6 GB before compression |
| Logs (Elasticsearch) | ~850/min, ~0.6 MB/min | 3 days (`LOG_RETENTION_DAYS`) | ~2.5 GB |
| KPI windows | 20 services × 2/min | 7 days (`METRICS_RETENTION_DAYS`) | small |
| Kafka | — | 6 h or 1 GB per partition | ≤ 9 GB worst case |

Total memory footprint: ~3.5 GB across all data-node containers (Elasticsearch ~1.6 GB, Neo4j ~1 GB, Kafka ~0.6 GB).

### Changing retention

Edit `.env` (`SPAN_TTL_HOURS`, `METRICS_RETENTION_DAYS`, `AUDIT_RETENTION_DAYS`, `LOG_RETENTION_DAYS`), then restart `traces-consumer` / `metrics-consumer` / `logs-consumer`: the MongoDB consumers update TTL indexes on start (`collMod`), and MongoDB removes expired documents within a minute.

### Boot and reboot

What starts automatically (configured idempotently by `sudo ./scripts/host-prep.sh`):

- `containerd`, `docker`, and `tailscaled` are enabled at boot.
- `docker.service` starts after `tailscaled` and waits up to 60 s for the Tailscale IP.
- `net.ipv4.ip_nonlocal_bind=1`: Docker can bind ports to the Tailscale IP even if `tailscale0` gets its address late, so containers do not fail to start on boot.
- Every long-running data service has `restart: unless-stopped` and a health check (Kibana and `bench-api` only restart if they were running before the reboot).

One-time manual host configuration:

| Step | How |
|---|---|
| Never sleep on AC power | Settings → Power → Automatic Suspend: off when plugged in; or `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` |
| Keep running with the lid closed | `/etc/systemd/logind.conf`: `HandleLidSwitchExternalPower=ignore`, then `sudo systemctl restart systemd-logind` |
| Tailscale key never expires | Admin console → Machines → `nour-pc` → ⋯ → Disable key expiry |
| (Optional) Power back on after a power cut | BIOS/UEFI: "Restore on AC power loss" = Power On |

#### Reboot test (run once, and again after changing `host-prep.sh` or `docker-compose.data.yml`)

1. Before: `./scripts/data-node.sh verify` → `RESULT: OK`; note the topic end offsets.
2. `sudo reboot`. Do not log in to a desktop session for the first minute (services must not depend on user login).
3. From Yesmine's PC: `tailscale ping nour-pc`, then `./scripts/check-from-app-node.sh` until all ports are open. Note how long it took after power-on.
4. On Nour's PC: `./scripts/data-node.sh verify` → `RESULT: OK`, consumer lag back near 0, topic offsets higher than before (the collector's queue resent what it buffered).
5. Record the result below:

| Date | Ports open after power-on | Data node verify | Notes |
|---|---|---|---|
| | | | |

If ports are still unreachable after 3 minutes: `systemctl status tailscaled docker`, `docker compose -f docker-compose.data.yml ps -a`, then `./scripts/data-node.sh up`.

---

## App node (Yesmine's PC)

1. Clone the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) and pin `git checkout f03539f3` (collector-contrib `0.166.0`).
2. Copy [`config/otel-collector/otelcol-config-extras.yml`](../config/otel-collector/otelcol-config-extras.yml) (for `make start-minimal`) or [`otelcol-config-extras.noo11y.yml`](../config/otel-collector/otelcol-config-extras.noo11y.yml) (for `make start-minimal-noo11y`) to `src/otel-collector/otelcol-config-extras.yml` in the demo checkout, and set `exporters.kafka/sentinel.brokers` to `["<NOUR_TS_IP>:9092"]`.
3. In `sentinel-observability`: `cp .env.example .env`, set `NOUR_TS_IP`, `YESMINE_TS_IP`, `BIND_IP=<YESMINE_TS_IP>`, `DEMO_FLAGD_DIR`, `OPERATOR_PASSWORD`, `LLM_API_KEY`, and matching database URIs/credentials.
4. Check Tailscale connectivity to the data node: `./scripts/check-from-app-node.sh`.
5. Start the app services (`detector`, `analyzer`, `dashboard`):
   ```bash
   docker compose -f docker-compose.app.yml up -d --build
   ```
6. Open the dashboard at `http://<YESMINE_TS_IP>:8501`. To force offline fallback reports (e.g., to preserve Groq quota during load or recovery tests):
   ```bash
   docker compose -f docker-compose.app.yml -f docker-compose.fallback.yml up -d analyzer
   ```

---

## Troubleshooting

| Symptom | Check |
|---|---|
| A consumer restarts in a loop | `docker compose -f docker-compose.data.yml logs --tail 50 <consumer>`; a `PermissionError` on `/app/...` means host file permissions: `find . -type f ! -name .env -exec chmod a+r {} +` and rebuild |
| Topic offsets do not move | On the app node: `docker logs otel-collector` and `./scripts/check-from-app-node.sh` |
| Consumer lag keeps growing | `docker stats`: consumer at its memory limit, or MongoDB / Elasticsearch saturated |
| `kafka-init` fails | `docker compose -f docker-compose.data.yml logs kafka-init` |
| Elasticsearch exits at start | Check `vm.max_map_count` (`sudo ./scripts/host-prep.sh`) or container memory |
| Disk filling up | `./scripts/check-data-node.sh` (sizes), then lower `SPAN_TTL_HOURS` or `LOG_RETENTION_DAYS` |
| App service exits with code `78` | Credentials or permission failure on a required database ([common/connectivity.py](../common/connectivity.py)); check the logged `.env` variable hint |
