# Storage schemas

Schema artifacts and database definitions for Sentinel's polyglot storage layer. See [`docs/data-model.md`](../../docs/data-model.md) for the full data contract.

- [`incident.schema.json`](incident.schema.json): JSON Schema (Draft 2020-12) for incident documents in MongoDB (`sentinel.incidents`).
- MongoDB indexes & TTLs: defined programmatically in [`storage/mongodb.py`](../mongodb.py) (`ensure_indexes()`).
- Elasticsearch index template & strict mapping: defined in [`storage/elastic.py`](../elastic.py) (`TEMPLATE` / `ensure_template()`).
- Neo4j uniqueness constraints: defined in [`storage/neo4j_store.py`](../neo4j_store.py) (`CONSTRAINTS` / `ensure_schema()`).
