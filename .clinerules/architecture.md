# Streamer — Project Rules

Local single-node Confluent Platform stack (Docker Compose only) that the sibling `malstrek` repo
(`../malstrek`) depends on. No application code, schemas, topics or connector configs live here.

## Contents
| Path | Contents |
|---|---|
| `compose.yml` | `broker` (KRaft, combined broker+controller), `schema-registry`, `connect`, `control-center`, `prometheus`, `alertmanager`, `ksqldb-server`, `rest-proxy`, `flink-jobmanager`/`flink-taskmanager`/`flink-sql-client` |
| `Dockerfile` | `connect` image: `cp-server-connect-base` + `confluentinc/kafka-connect-jdbc` (JDBC sink, bundles the PostgreSQL driver) via `confluent-hub install` |
| `vol/config/*-generated.yml` | Prometheus/Alertmanager/Control Center config, mounted at `/mnt/config` |
| `.env` (gitignored) | `CLUSTER_ID` for KRaft, generated as described in the README; there is no `.env.example` |

## Contract with malstrek (change malstrek in the same effort, or don't change it)
- Network: the compose default network `streamer_default`, joined by malstrek as `external`. Its name
  comes from the directory name, so don't rename the directory, add a top-level `name:`, or set
  `COMPOSE_PROJECT_NAME`.
- Endpoints: `broker:29092`, `schema-registry:8081`, `connect:8083` (host ports 9092/8081/8083).
  malstrek hardcodes them in `compose.yml`, `.env.example` and `scripts/init_kafka.py`.
- Connect must provide `io.confluent.connect.jdbc.JdbcSinkConnector` (PostgreSQL dialect) and the Avro
  converter, and answer `GET /health` (polled by malstrek's `init-kafka`).
- Single node: all replication factors are 1; malstrek creates topics and DLQs with factor 1.
- Topics, Avro subjects and connectors are owned and created by malstrek's `init-kafka`; never add them here.

## Conventions
- Pin every image and connector version (no `latest`). Upgrade Confluent images together: platform
  images (currently 8.1.1), the `connect` base image and the `CLASSPATH` monitoring-interceptors jar
  must match; Control Center/Prometheus/Alertmanager are versioned separately (currently 2.2.1).
- Only placeholder secrets in tracked files (e.g. the `dummy` telemetry key); real values go in `.env`.
- Comment only for non-obvious *why* (e.g. `# CLASSPATH required due to CC-2422`).

## Verification
- Always: `docker compose config --quiet`.
- `connect` or `Dockerfile` changes: `docker compose build connect && docker compose up -d`, then
  `curl -s localhost:8083/connector-plugins` must list `JdbcSinkConnector`.
- Changes that touch the contract: from `../malstrek`, `docker compose up init-kafka` must exit 0.
- There are no tests, CI or Python in this repo.

## Plan mode
List the services that change and say whether any item in the malstrek contract is affected.
