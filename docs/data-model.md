# Data model (data contract)

What the ingestion consumers write, and what the app services (detector, analyzer, dashboard) read. Changing a field here is a contract change: update this file in the same pull request and notify the team.

Storage helpers exist for all stores below—prefer them over raw driver queries:
- [`storage/mongodb.py`](../storage/mongodb.py)
- [`storage/redis_store.py`](../storage/redis_store.py)
- [`storage/neo4j_store.py`](../storage/neo4j_store.py)
- [`storage/elastic.py`](../storage/elastic.py)

## Kafka topics

| Topic | Producer | Payload | Consumer group |
|---|---|---|---|
| `otel.metrics` | collector `kafka/sentinel` | OTLP/JSON `ExportMetricsServiceRequest` | `sentinel-metrics` |
| `otel.traces` | collector `kafka/sentinel` | OTLP/JSON `ExportTraceServiceRequest` | `sentinel-traces` |
| `otel.logs` | collector `kafka/sentinel` | OTLP/JSON `ExportLogsServiceRequest` | `sentinel-logs` |

Each topic has 3 partitions, retention 6 h or 1 GB per partition, and 2 MiB max message size (auto-creation disabled; created by `kafka-init`). In OTLP/JSON, 64-bit integers (timestamps, counts) are JSON strings and IDs are hex. Real captured payloads: [telemetry-formats.md](telemetry-formats.md).

## MongoDB (`sentinel` database)

All timestamps are UTC `Date`s (`tz_aware=True`).

### `service_kpis`: one document per service per 30 s window (main detector input)

Derived from the `span_metrics` connector (`traces.span.metrics.calls` and `traces.span.metrics.duration`).

| Field | Type | Meaning |
|---|---|---|
| `service` | string | `service.name` |
| `window_start`, `window_end` | Date | `[start, end)`, aligned on multiples of 30 s |
| `window_s` | int | `30` |
| `basis` | string | `requests` = SERVER + CONSUMER spans; `all` = every span kind (only for services that serve no requests, e.g. `load-generator`) |
| `calls` | number | Spans in the window |
| `errors` | number | Spans with status `ERROR` |
| `request_rate` | number | Calls per second |
| `error_rate` | number | `errors / calls` (`0` when `calls == 0`) |
| `avg_ms`, `p50_ms`, `p95_ms`, `p99_ms` | number or null | Latency in ms; percentiles interpolated from histogram buckets |

- Unique index on `(service, window_start)`. TTL on `window_end` after `METRICS_RETENTION_DAYS` (default `7`).
- **No document = no traffic in that window**: the detector treats a short gap as 0 calls, while a gap longer than 15 minutes (`MAX_FILL_GAP_WINDOWS = 30`) is treated as a pipeline outage (missing data) rather than zero traffic. A window is written ~20 s after it ends (`METRICS_GRACE_S`).

### `metric_windows`: every metric, per service, per 30 s window

| Field | Type | Meaning |
|---|---|---|
| `service`, `metric`, `unit` | string | Service, metric name, and unit |
| `kind` | string | `gauge`, `counter` (monotonic sum, stored as delta), or `histogram` |
| `window_start`, `window_end` | Date | Window bounds |
| `count`, `sum`, `avg`, `min`, `max` | number or null | Over points (gauge/counter) or observations (histogram); `min`/`max` are `null` for cumulative histograms |
| `last` | number | Gauges only |
| `rate_per_s` | number | Counters only: `sum / 30` |
| `p50`, `p95`, `p99` | number | Histograms only, in the metric's unit |

Attributes are aggregated away (one series per `(service, metric)`). Unique index on `(service, metric, window_start)`. TTL on `window_start` after `METRICS_RETENTION_DAYS` (default `7`).

### `incidents`: written by the detector, updated by the analyzer and dashboard

Shape: [`storage/schemas/incident.schema.json`](../storage/schemas/incident.schema.json) (`created_at` / `updated_at` stored as UTC `Date`s). Helpers return the Mongo `_id` as string field `id`. No TTL.

Key helpers: `insert_incident`, `list_incidents(limit, status, service)`, `get_incident`, `claim_open_incident` (atomically `open` → `analyzing`, oldest first; also reclaims incidents stuck in `analyzing` for 5 minutes), and `update_incident(id, fields, actor="system")` (audited to `audit`).

Analyzer fields (optional for older incidents):

| Field | Type | Meaning |
|---|---|---|
| `trust` | object | Observability trust score ([`analysis/trust.py`](../analysis/trust.py)): `score` (`0–100`), `level` (`high` ≥ 75, `medium` ≥ 50, else `low`), `components` (`freshness`, `observations`, `signals`, `graph`, `0–25` each), `notes` (list of strings) |
| `detection_confidence` | string | `high` / `medium` / `low`: `zscore` (`\|z\| ≥ 6` high, `≥ 4` medium, else low); `low_volume` error rule (`≥ 80%` errors high, else medium); `low_volume_latency` (`medium`) |
| `offline_report` | bool | `true` when `report` is the offline fallback (text starts with `[offline fallback report`) |

Automatic actions (`mode: automatic`: `notify`, `annotate`, and `disable_feature_flags` only when `AUTO_ROLLBACK=true`, `trust.level == "high"`, `detection_confidence == "high"`, and at least `AUTO_ROLLBACK_MIN_CALLS = 10` calls behind the anomaly) run while the analyzer holds the claimed incident and are stored directly as `done` / `failed` in `update_incident` (audited as `incident.update`).

Each element of `actions` ([`analysis/actions.py`](../analysis/actions.py)) has a 12-hex-char `id` (assigned by `insert_incident` / `update_incident` when missing, and backfilled by `backfill_action_ids()`) and a `status` moving strictly along single-action atomic transitions:

| Transition | Function | Caller | Extra fields set |
|---|---|---|---|
| `proposed` → `approved` / `rejected` | `decide_action(incident_id, action_id, decision, actor)` | dashboard | `decided_by`, `decided_at` |
| `approved` → `executing` | `claim_approved_action(actor, incident_id=None)` | analyzer | `claimed_at` |
| `executing` → `done` / `manual` / `failed` | `finish_action(incident_id, action_id, status, result)` | analyzer | `result`, `finished_at` |

Each call succeeds only if the action is still in the expected `from_status` and writes an `action.transition` entry to `audit`. `update_incident` must not be used to mutate an individual action once stored.

### `experiments`: one document per fault-injection run ([`experiments/scenarios.py`](../experiments/scenarios.py))

| Field | Type | Meaning |
|---|---|---|
| `scenario`, `description` | string | Scenario name (e.g. `payment-failure`) and description |
| `flag`, `variant` | string or null | `flagd` flag switched on (`null` for `baseline`) |
| `target_service` | string | Service whose KPIs should move first |
| `expected_metrics` | list | KPIs the detector should flag (`error_rate`, `p95_ms`, `request_rate`) |
| `also_affected` | list | Upstream services that may fail too (count as detections) |
| `start`, `end`, `duration_s` | Date, Date, int | Fault window |
| `status` | string | `running`, `done`, `interrupted`, `failed`, or `invalid` |

Read by [`experiments/evaluation.py`](../experiments/evaluation.py) (precision, recall, time to detect) and [`detection/baseline.py`](../detection/baseline.py). No TTL.

### `audit`: append-only trail of changes

`{time, actor, action, target, details}`; written by `update_incident` (`incident.update`), `transition_action` (`action.transition`), and `audit_event()`. TTL on `time` after `AUDIT_RETENTION_DAYS` (default `30`).

### `spans`: one document per span

| Field | Type |
|---|---|
| `trace_id`, `span_id`, `parent_span_id` (null for roots) | hex string |
| `service`, `name`, `scope` | string |
| `kind` | `SERVER`, `CLIENT`, `PRODUCER`, `CONSUMER`, `INTERNAL`, `UNSPECIFIED` |
| `start`, `end` | Date |
| `duration_ms` | number |
| `status_code` | `UNSET`, `OK`, `ERROR` |
| `status_message` | string or null |
| `attributes`, `resource` | object (OTel keys kept, e.g. `attributes["http.route"]`) |
| `events` | list of `{name, time, attributes}` (first 20) |
| `http_method`, `http_status`, `http_route`, `rpc_service`, `rpc_method`, `db_system`, `messaging_system`, `peer_service` | copied from attributes when present |

Unique index on `(trace_id, span_id)`. TTL on `start` after `SPAN_TTL_HOURS` (default `6`: the demo produces ~2,700 spans / ~4.5 MB per minute, so 6 h is ~1 million spans).

## Redis

Redis runs with `maxmemory 256mb` and `noeviction`: **every key written by Sentinel must have a TTL**.

| Key / Channel | Type | TTL / Limit | Content |
|---|---|---|---|
| `sentinel:services` | set | — (bounded set of service names) | Every service seen |
| `sentinel:kpi:latest:<service>` | hash | 24 h (`86400` s) | Last closed `service_kpis` document (strings; `null` = `""`) |
| `sentinel:kpi:series:<service>` | list | 24 h (`86400` s), max `240` items | Last 240 KPI windows (2 h) as JSON, newest first |
| `sentinel:heartbeat:<consumer>` | string | 120 s | JSON stats of `metrics-consumer`, `traces-consumer`, `logs-consumer` |
| `sentinel:kpi` | pub/sub channel | — | One JSON KPI document each time a window closes |
| `incident:dedup:<service>:<metric>` | string | 300 s | Detector dedup lock (`SET NX EX`), via `try_acquire_incident_lock` |
| `sentinel:notifications` | list + pub/sub | 24 h (`86400` s), max `200` items | Recent `notify` actions as JSON (`time`, `incident_id`, `service`, `metric`, `value`, `text`) |

## Neo4j

Unique constraints: `Service.name` (`service_name`) and `Dependency.key` (`dependency_key`).

```cypher
(:Service {name, first_seen, last_seen})
(:Dependency {key: "database:redis", name, type})       // type: database | messaging
(:Service)-[:CALLS {calls, errors, duration_ms_sum, first_seen, last_seen, last_error}]->(:Service)
(:Service)-[:USES  {calls, errors, duration_ms_sum, first_seen, last_seen, last_error}]->(:Dependency)
```

An edge `A -[:CALLS]-> B` means a span of `B` had a parent span in `A`. Counters are cumulative since edge creation; `last_seen` / `last_error` indicate recent activity. Written every 10 s by `traces-consumer`.

Read helpers in [`storage/neo4j_store.py`](../storage/neo4j_store.py): `get_service_graph`, `get_dependency_graph`, `get_upstream`, `get_downstream`, `get_neighbours`, `get_dependencies`, and `get_silent_services`.

## Elasticsearch

Daily indices `sentinel-logs-YYYY.MM.DD` (template `sentinel-logs`, 1 shard, 0 replicas, `5s` refresh interval, deleted after `LOG_RETENTION_DAYS` = `3`). Mapping is `dynamic: "strict"`:

| Field | Type |
|---|---|
| `@timestamp` | `date` |
| `service`, `level` (`TRACE` … `FATAL`, `UNSPECIFIED`), `severity_text`, `trace_id`, `span_id`, `scope` | `keyword` |
| `severity_number` | `byte` |
| `body` | `text`, plus `body.raw` (`keyword`, `ignore_above: 512`) for aggregations |
| `attributes`, `resource` | `flattened` (`ignore_above: 1024`, query as `attributes.app.user.id`) |

Read helpers in [`storage/elastic.py`](../storage/elastic.py): `search_logs` (errors first), `error_counts_by_service`, `top_error_messages`.
