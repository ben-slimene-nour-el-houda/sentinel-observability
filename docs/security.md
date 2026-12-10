# Access control (D9)

Initial development runs with admin accounts, Elasticsearch security off, and network isolation via Tailscale (ACLs + ports bound to the Tailscale IP; Kafka plaintext since Tailscale WireGuard encrypts cross-node traffic). Production/milestone runs switch on least-privilege access control using the settings below. Everything is opt-in through `.env`: until a username/password pair is set, behaviour stays unchanged.

## Least-privilege matrix

| Component | User / Env prefix | Rights |
|---|---|---|
| **MongoDB** | `MONGO_INGEST_*` (consumers) | `readWrite` + `dbAdmin` on `sentinel` (`dbAdmin` for TTL index `collMod`) |
| | `MONGO_APP_*` (detector, analyzer, dashboard, scenarios) | Custom role `sentinel_app`: read all of `sentinel`; `insert` / `update` only on `incidents`, `experiments`, `audit` |
| | `MONGO_READONLY_*` (read-only queries / probes) | `read` on `sentinel` |
| | root (`MONGO_ROOT_*`) | Administration, `bench-api`, `db-users` only |
| **Redis** | `REDIS_INGEST_*` | `sentinel:*` keys: read and write; publish on `sentinel:*`; no `@dangerous` commands |
| | `REDIS_APP_*` | **Read-only** on `sentinel:*`, pub/sub on `sentinel:*`; writes only via two selectors: `(~incident:* +get +exists +ttl +set +expire +del)` for dedup locks and `(~sentinel:notifications +lpush +ltrim +expire)` for notifications |
| | `default` (`REDIS_PASSWORD`) | Administration |
| **Elasticsearch** | `ES_INGEST_*` (`sentinel_logs_writer`) | Write/manage `sentinel-logs-*`, manage index templates |
| | `ES_APP_*` (`sentinel_logs_reader`) | Read `sentinel-logs-*` |
| | `elastic` (`ELASTIC_PASSWORD`) | Administration; `kibana_system` for Kibana |
| **Neo4j** | `neo4j` | Community Edition: single user, no RBAC (see Limitations) |

Verified against a real Redis 7 server (3 Dec): every app operation succeeds (dedup lock, KPI and heartbeat reads, `MULTI` + `LPUSH`/`LTRIM`/`EXPIRE`/`PUBLISH` on `sentinel:notifications`, `LRANGE`/`LLEN`), while `DEL`, `EXPIRE`, `SET`, `HSET`, or `LPUSH` on other keys, `FLUSHALL`, `FLUSHDB`, `CONFIG`, `KEYS`, `ACL`, `SHUTDOWN`, and `DEBUG` are denied. The ingest user cannot write `incident:*`, keys outside `sentinel:*`, or admin commands.

## Switching it on

**This restarts the data node** (Redis, Elasticsearch, Kibana, consumers); from that moment, the app node cannot connect until it receives the new credentials. Coordinate with the app node operator first.

1. **Generate credentials on the data node** ([`scripts/credentials.py`](../scripts/credentials.py) fills only empty variables, creates a `0600` backup `.env.before-security`, and never prints secrets):
   ```bash
   python3 scripts/credentials.py status
   python3 scripts/credentials.py generate
   ```
2. **Restart with security on and verify**:
   ```bash
   ./scripts/data-node.sh up                     # ends with RESULT: OK
   docker compose -f docker-compose.data.yml logs db-users          # "created" / "put" lines
   docker compose -f docker-compose.data.yml run --rm --no-deps --entrypoint python db-users \
     -m storage.access_control --check                              # every user "exists"
   docker compose -f docker-compose.data.yml run --rm --no-deps -v "$PWD:/app" \
     -e SENTINEL_SECURITY=1 --entrypoint python metrics-consumer \
     -m pytest -q tests/integration                                 # data + permission tests
   ```
3. **Transfer app credentials once over the Tailscale tunnel** (WireGuard-encrypted; never commit to Git or paste in chat — Taildrop only works within a single Tailscale account, so use port `8090` after stopping `bench-api`):
   ```bash
   python3 scripts/credentials.py app-file
   docker compose -f docker-compose.data.yml --profile bench stop bench-api
   nc -l -N <NOUR_TS_IP> 8090 < sentinel-app-credentials.env   # Nour: serves one connection, exits
   nc <NOUR_TS_IP> 8090 > sentinel-app-credentials.env         # Yesmine, while Nour's waits
   chmod 600 sentinel-app-credentials.env                      # Yesmine
   shred -u sentinel-app-credentials.env                       # Nour, once confirmed
   ```
   (`sudo apt install netcat-openbsd` if `nc` is missing.) Fallback if port `8090` is unreachable: encrypt with `gpg --symmetric sentinel-app-credentials.env`, send the `.gpg` file, and share the passphrase by voice or in person.
4. **Apply on the app node**: merge the variables below into `.env`, run `docker compose -f docker-compose.app.yml up -d`, verify the dashboard and analyzer logs, and delete `sentinel-app-credentials.env`.

### Variables set on the app node

| Variable | Value (e.g. `<NOUR_TS_IP>` = `100.66.211.28`) | Used by |
|---|---|---|
| `MONGODB_URI` | `mongodb://sentinel_app:<pw>@<NOUR_TS_IP>:27017/?authSource=admin` | detector, analyzer, dashboard, scenarios, evaluation |
| `MONGODB_READONLY_URI` | `mongodb://sentinel_readonly:<pw>@<NOUR_TS_IP>:27017/?authSource=admin` | Reserved for read-only / planned natural-language query tooling (also tested in `test_security.py` and `recovery_test.py`) |
| `REDIS_URL` | `redis://sentinel_app:<pw>@<NOUR_TS_IP>:6379/0` | detector, dashboard, action engine |
| `ELASTICSEARCH_URL` | `http://<NOUR_TS_IP>:9200` | analyzer, dashboard |
| `ELASTICSEARCH_USERNAME`, `ELASTICSEARCH_PASSWORD` | `sentinel_app`, `<pw>` | analyzer, dashboard ([`storage/elastic.py`](../storage/elastic.py) authenticates when both are set) |
| `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD` | `bolt://<NOUR_TS_IP>:7687`, `neo4j`, `<pw>` | analyzer, dashboard (Community Edition has one user) |

The app node does **not** need admin passwords (`MONGO_ROOT_*`, `REDIS_PASSWORD`, `ELASTIC_PASSWORD`) or any `*_INGEST_*` credentials.

To revert: restore `.env.before-security` on the data node (`cp .env.before-security .env`) and the previous `.env` on the app node, then `up -d` on both.

### Permission tests (Gate G1)

[`tests/integration/test_security.py`](../tests/integration/test_security.py) verifies without mutating live data:

- **MongoDB**: `sentinel_readonly` reads but cannot insert, update, or delete; `sentinel_app` writes only `incidents`, `experiments`, `audit` (and cannot delete/drop); `sentinel_ingest` cannot read `admin`.
- **Redis (`ACL DRYRUN`)**: validates allowed and denied commands for `sentinel_app` and `sentinel_ingest`, and verifies invalid passwords are rejected.
- **Elasticsearch**: anonymous requests fail; `sentinel_app` can search `sentinel-logs-*` but cannot write or delete; `sentinel_ingest` writes only `sentinel-logs-*` and cannot manage cluster security.

App-side checks (`tests/unit/test_dashboard_auth.py` and `test_action_transitions.py`): viewers cannot approve actions, and every approval writes to `audit`.

## Wrong or missing credentials on the app node

At startup, [`common/connectivity.py`](../common/connectivity.py) checks MongoDB and Redis (required) for `detector`, and MongoDB + Redis (required) plus Neo4j + Elasticsearch (optional evidence) for `analyzer`. Failures log one secret-free line naming the store, user, and `.env` variable to fix:

```text
MongoDB: authentication failed for user 'sentinel_app': wrong user name or password. Check MONGODB_URI in .env.
```

A credential or permission failure on a required store exits immediately with code `78` (`EX_CONFIG`) instead of repeating tracebacks every polling cycle; an unreachable store logs a warning and retries. The dashboard displays these checks as red banners at the top of the page.

## Dashboard roles

The dashboard is **read-only** by default (`viewer`): **Approve**, **Reject**, **Mark resolved**, and **Resolve all…** are hidden. Operators sign in via the sidebar using their name and `OPERATOR_PASSWORD` from `.env` (if empty, login is disabled and the UI stays read-only). Five consecutive wrong passwords trigger a 30 s lockout.

Every operator decision goes through `decide_action` (atomic single-action update) or `update_incident`, recording `actor: "operator:<name>"` in `audit`. Implementation: [`dashboard/auth.py`](../dashboard/auth.py); tests: [`tests/unit/test_dashboard_auth.py`](../tests/unit/test_dashboard_auth.py).

Limits: one shared operator password (no per-user accounts); session state expires when the browser tab closes or the dashboard restarts.

## Audit

- Every incident and action state transition (`update_incident`, `transition_action`) is appended to MongoDB `audit` with actor, UTC timestamp, and changed fields (`30`-day TTL).
- Redis: `ACL LOG` records denied commands (`redis-cli ACL LOG 20` as admin).
- Native Elasticsearch and MongoDB audit logs require commercial licenses (Elastic Gold, MongoDB Enterprise); application-level auditing in MongoDB `audit` covers operator and system actions instead.

## Limitations

- **Neo4j Community** has no role-based access control: consumers and app services share the `neo4j` user. Mitigated by Tailscale network isolation and parameterized Cypher queries in [`storage/neo4j_store.py`](../storage/neo4j_store.py) (no user-supplied Cypher).
- **Kafka** uses a `PLAINTEXT` listener with no SASL authentication; reachable only over Tailscale from `yesmine-pc` per [`infra/tailscale/acl.hujson`](../infra/tailscale/acl.hujson).
- **No TLS on database ports**: Tailscale (WireGuard) encrypts all cross-node traffic.
