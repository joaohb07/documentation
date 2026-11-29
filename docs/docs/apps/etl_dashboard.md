# Job Market ETL & Analytics Platform

<p align="left">
  <a href="https://jhbserver.tail4bcb71.ts.net/etl-dashboard/" target="_blank">
    <img alt="Live Preview" src="https://badgen.net/badge/icon/Live%20Preview?icon=terminal&label=Self-Hosted&color=blue" />
  </a>
  <a href="https://github.com/joaohb07/etl-job-market-pipeline" target="_blank">
    <img alt="GitHub Repository" src="https://badgen.net/badge/icon/Source%20Code?icon=github&label=GitHub&color=black" />
  </a>
  <img alt="Engine" src="https://badgen.net/badge/ETL/Python%20%2B%20PySpark%203.5?color=E25A1C" />
  <img alt="Architecture" src="https://badgen.net/badge/Data%20Lake/Medallion%20Parquet?color=blue" />
  <img alt="Messaging" src="https://badgen.net/badge/Event%20Bus/RabbitMQ%20%2B%20DLQ?color=FF6600" />
  <img alt="OLAP" src="https://badgen.net/badge/Analytics/Embedded%20DuckDB?color=FFF000" />
  <img alt="CI/CD" src="https://badgen.net/badge/CI%2FCD/GitHub%20Actions?color=black" />
</p>

> **An end-to-end, containerized Data Engineering & Full Stack Analytics platform** that ingests live remote/EU job market listings and ECB foreign-exchange rates, processes them through a **Medallion Architecture (`Bronze → Silver → Gold`)** using **PySpark**, dispatches asynchronous execution alerts over **RabbitMQ** (with TTL exponential backoff, Dead Letter Queue isolation, and a persistent in-app notification feed), and serves interactive analytics directly from **Parquet** partitions via an embedded **DuckDB** query engine and **React** dashboard with live schedule management — deployed with automated CI/CD to a self-hosted Ubuntu home server.

---

## Quick Links

- **Live Production Dashboard:** [https://jhbserver.tail4bcb71.ts.net/etl-dashboard/](https://jhbserver.tail4bcb71.ts.net/etl-dashboard/)
- **Source Code Repository:** [github.com/joaohb07/etl-job-market-pipeline](https://github.com/joaohb07/etl-job-market-pipeline)
- **Service Sub-Docs:** `etl/README.md`, `notification-service/README.md`, `dashboard/README.md` (inside the repository)

---

## System Architecture & Infrastructure

The platform runs as a decoupled, 4-container Docker Compose stack inside a private Ubuntu home-lab environment. Public ingress is routed securely through **Tailscale Funnel** and **Nginx Proxy Manager** (`/etl-dashboard/`), while internal broker communication and Data Lake storage remain isolated on dedicated bridge networks and shared Docker volumes.

```mermaid
flowchart TD
    Client["🌐 Browser / Client<br/>(HTTPS Request)"] --> Funnel["🔒 Tailscale Funnel<br/>(TLS Termination :443)"]
    Funnel --> NPM["🔀 Nginx Proxy Manager<br/>(Reverse Proxy :80)"]
    NPM -->|"Subpath Rewrite<br/>/etl-dashboard/ ➔ /"| Dash["🐳 job-market-dashboard<br/>(Node 22 + DuckDB + React :3000)"]

    subgraph External ["External Public REST APIs"]
        Remotive["🌐 Remotive API<br/>(Remote Tech Jobs)"]
        Arbeitnow["🌐 Arbeitnow API<br/>(EU / Global Jobs)"]
        Frankfurter["💱 Frankfurter API<br/>(ECB FX Rates)"]
    end

    subgraph InternalStack ["Docker Compose Stack (job-market-net)"]
        subgraph ETLService ["1. Batch Ingestion & PySpark Engine (job-market-etl)"]
            Extractor["📥 Python Extractor<br/>(Retry/Backoff + Pruning)"]
            Spark["⚡ PySpark 3.5 Transformer<br/>(Explicit Schemas + FX Broadcast Join)"]
            DQ{"🛡️ Data Quality Gate"}
        end

        subgraph Volumes ["Shared Docker Volumes"]
            Lake[("🗄️ Data Lake (./data)<br/>Bronze JSONL ➔ Silver & Gold Parquet")]
            Metrics[("📊 Telemetry & Control (./metrics)<br/>last_run.json • notifications.json • schedule_config.json")]
        end

        subgraph EventBus ["2. Event Bus & Notification Store"]
            Notifier["⚡ job-market-notifier<br/>(Express Producer & AMQP Worker :4000)"]
            RMQ[["🐇 job-market-rabbitmq<br/>(Topic Exchange + Retry TTL + DLQ)"]]
        end

        subgraph Serving ["3. Embedded OLAP & SPA"]
            DuckDB["🦆 Embedded DuckDB (:memory:)"]
            Express["⚡ Express BFF & Vite SPA"]
        end
    end

    Remotive & Arbeitnow & Frankfurter --> Extractor
    Extractor --> Lake
    Lake <--> Spark --> DQ --> Lake
    Metrics -.->|"Polled every 10s"| Extractor
    Extractor & DQ -.-> Metrics
    Metrics -.->|"POST /events"| Notifier
    Notifier <--> RMQ
    Notifier --> Metrics

    Lake -->|"read_parquet(..., hive_partitioning=true)"| DuckDB
    Metrics <--> Express
    Notifier <-.->|"GET /health & /notifications"| Express
    DuckDB --> Express
    Dash --> Serving
```

### Key Architectural Decisions

1. **Dual-Network Ingress & Internal Stack Isolation (`global-proxy` vs. `job-market-net`):**
   - Only `job-market-dashboard` attaches to the shared `global-proxy` network so **Nginx Proxy Manager** can route `/etl-dashboard/` traffic to port `3000`.
   - `job-market-etl`, `job-market-notifier`, and `job-market-rabbitmq` operate strictly inside the isolated `job-market-net` bridge network, keeping the AMQP broker (`:5672` / `:15672`) and event ingestion endpoint (`:4000`) inaccessible from external networks.
2. **Zero-Warehouse OLAP with Embedded DuckDB:**
   - Instead of deploying an external analytical warehouse (such as PostgreSQL, ClickHouse, or Trino), the dashboard embeds **DuckDB (`@duckdb/node-api`)** in-memory (`:memory:`), querying Hive-partitioned `Silver` and `Gold` Parquet files directly from the mounted `./data` volume (`:ro`) with predicate pushdown.
3. **Medallion Lakehouse (`Bronze → Silver → Gold`) with Explicit Contracts:**
   - Raw API responses are persisted untouched as JSON Lines (`Bronze`), validated against explicit PySpark `StructType` schemas, enriched with EUR compensation via broadcast FX joins (`Silver`), and pre-aggregated into analytical Parquet tables (`Gold`).
4. **Asynchronous Event Bus with TTL Exponential Backoff & DLQ:**
   - Pipeline completion and failure events are published asynchronously to `notification-service` (`POST /events`), routed through RabbitMQ topic exchanges, retried via per-message TTL expiration (`2s → 4s → 8s`) without blocking the Node.js event loop, quarantined in a Dead Letter Queue upon exhaustion, and persisted to `metrics/notifications.json` for the in-app Notification Center.
5. **Dynamic Runtime Schedule Control & Single-Origin Subpath Serving:**
   - The dashboard writes schedule updates (`1h`, `3h`, `6h`, `12h`, `24h`, or `paused`) to `metrics/schedule_config.json`, which the ETL entrypoint polls every 10 seconds without container restarts.
   - The React SPA uses relative asset paths (`base: './'`) and relative API fetches (`fetch('api/...')`), operating identically on `localhost:3000` and behind Nginx subpath rewriting at `/etl-dashboard/`.

---

## Automated CI/CD Pipeline

Every pull request and push to `main` runs through automated quality gates across all three services before deploying to the Ubuntu home server:

```mermaid
flowchart TD
    PR["📝 Pull Request / Push to main"] --> CI["🧪 CI Workflow (ci.yml)"]

    subgraph QualityGates ["Automated Multi-Service Quality Gates"]
        Pytest["ETL Tests<br/>(Pytest + Local PySpark JVM)"]
        NotifTest["Notification Service Tests<br/>(Node.js native node:test + Mock AMQP)"]
        DashTest["Dashboard & DuckDB Tests<br/>(Node.js native node:test + Vite Build)"]
    end

    CI --> Pytest
    CI --> NotifTest
    CI --> DashTest

    Pytest & NotifTest & DashTest -->|"All Checks Green ✅"| CD["🚀 CD Workflow (deploy.yml)"]
    CD --> TS["🔐 Tailscale Ephemeral Node<br/>(TS_AUTHKEY)"]
    TS --> SSH["🖥️ SSH to Ubuntu Server<br/>(git pull + docker compose up -d --build)"]
```

---

## Tech Stack & Service Breakdown

### 1. ETL & Medallion Data Engine (`etl/`)
- **Python 3.11 & Requests:** Resilient HTTP extraction client (`extractor.py`) with retry/backoff policies for **Remotive**, **Arbeitnow**, and **Frankfurter (ECB FX)** APIs, writing immutable JSONL snapshots (`data/bronze/<run_timestamp>/`) and automatically pruning stale Bronze directories.
- **Apache Spark (`PySpark 3.5`) & OpenJDK 17:** Enforces strict `StructType` input/output contracts (`job_schemas.py`), generates deterministic 16-character SHA-256 `job_id` surrogate keys, parses free-text salary ranges via regex, normalizes compensation to EUR using `F.broadcast(fx_lookup)` joins, deduplicates skill arrays, and materializes Hive-partitioned `Silver` (`jobs/`) and `Gold` (`top_skills`, `source_summary`) Parquet datasets using dynamic partition overwrite.
- **Data Quality Gates (`quality.py`):** Audits completeness (dropping rows missing `job_id`, `title`, or `company`), enforces uniqueness, sanitizes inverted or non-positive salary ranges (`salary_min_eur > salary_max_eur`) to `NULL`, and aborts runs if zero valid records remain.
- **Dynamic Scheduler (`entrypoint.sh`):** Polls `metrics/schedule_config.json` in 10-second increments to support live cadence switching or pausing without container rebuilds.

### 2. Event-Driven Notification Microservice (`notification-service/`)
- **Node.js (v22) & Express:** Exposes `POST /events` (`202 Accepted`) to decouple batch ETL execution from alert delivery, plus `/notifications`, `/health`, `/events/history`, and `/dlq` endpoints.
- **RabbitMQ (`rabbitmq:3-management-alpine` & `amqplib`):**
  - **`job_market.events` (Topic Exchange):** Routes `etl.pipeline.completed` and `etl.pipeline.failed` events to `job_market.notifications.q` (`prefetch(1)`).
  - **`job_market.notifications.retry.q`:** Holds transient failures using per-message AMQP `expiration` (`RETRY_BASE_DELAY_MS * 2^attempt`) before dead-lettering back to the main exchange.
  - **`job_market.events.dlx` & `job_market.notifications.dlq`:** Quarantines malformed JSON or retry-exhausted payloads with diagnostic headers (`x-retry-count`, `x-last-error`, `x-dead-lettered-at`).
- **Atomic In-App Feed Persistence (`dispatcher.js`):** Writes structured alert cards (`success`, `error`, `warning`) atomically (`tmp` + `rename`) to `metrics/notifications.json`, with optional external `WEBHOOK_URL` (Discord/Slack) forwarding.

### 3. Analytics Dashboard & Embedded OLAP BFF (`dashboard/`)
- **Embedded DuckDB (`@duckdb/node-api`):** Maintains a lazy `:memory:` `DuckDBInstance` singleton with isolated per-request `DuckDBConnection` handles, executing parameterized SQL queries (`$1`, `$2`, ...) with `read_parquet(..., hive_partitioning=true)` and native `list_contains(skills, $n)` array filtering.
- **Express BFF (`server/src/index.js`):** Serves the compiled SPA, exposes Gold/Silver analytics endpoints, proxies notification actions to `notification-service:4000` behind a `2000ms` `AbortController` timeout, and persists schedule updates to `metrics/schedule_config.json`.
- **React 19, Vite & Tailwind CSS (`client/`):** Interactive analytics dashboard featuring headline Gold KPIs, top skills distribution, paginated Silver Data Lake explorer, runtime ETL schedule controls, and an in-app Notification Center tab with unread badge counters.

### 4. Quality Assurance & Automated Testing
- **Pytest (`etl/tests/`):** Session-scoped local PySpark test suite validating FX rate inversion, Bronze JSONL pruning, salary regex parsing, Data Quality gates, Parquet materialization, and event bus dispatch.
- **Node.js Native Test Runner (`node:test`):**
  - `notification-service/tests/notification.test.js` validates producer validation, mock AMQP channel publishing, DLQ escalation, and notification feed persistence.
  - `dashboard/server/tests/analytics.test.js` validates DuckDB Parquet reads across Gold/Silver partitions, `last_run.json` telemetry parsing, and `GET`/`PUT /api/schedule`.

---

## HTTP API Reference

All dashboard endpoints are mounted under `/api` (accessible publicly via `/etl-dashboard/api/*`).

### Analytics & Data Lake Exploration

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/analytics/overview` | Queries latest Gold Parquet partitions (`source_summary` & `top_skills`) for total jobs, remote share `%`, average EUR salaries, and top skills |
| `GET` | `/api/jobs` | Queries Silver Parquet partitions with parameterized filters (`search`, `source`, `skill`, `remote=true`), `limit` (1–100), and `offset` |

### Pipeline Schedule, Notifications & Observability

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/schedule` | Read active ETL schedule (`mode`: `"scheduled"` or `"paused"`, `intervalSeconds`) from `schedule_config.json` |
| `PUT` | `/api/schedule` | Validate (`3600`, `10800`, `21600`, `43200`, `86400`) and atomically update ETL execution cadence |
| `GET` | `/api/notifications` | Proxy `{ unreadCount, notifications }` from `notification-service` for the in-app Notification Center |
| `PATCH` | `/api/notifications/read-all` | Mark all stored pipeline notifications as read and reset unread count |
| `DELETE` | `/api/notifications` | Clear all persisted notifications from memory and `notifications.json` |
| `GET` | `/api/observability` | Aggregate `metrics/last_run.json`, RabbitMQ worker health/counters, and active schedule configuration |
| `GET` | `/api/health` | Dashboard container liveness probe (`200 OK`) |

---

## Local Setup & Execution

### Prerequisites
- **Docker & Docker Compose** (no local Java, Spark, Python, or Node.js required)

### 1. Clone & Configure Environment

```bash
git clone https://github.com/joaohb07/etl-job-market-pipeline.git
cd etl-job-market-pipeline

cp .env.example .env
```

*(Optional)* Customize `.env` variables such as `RUN_MODE` (`scheduled`, `paused`, `once`), `SCHEDULE_INTERVAL_SECONDS` (default `21600` = 6h), `NOTIFY_ON_SUCCESS` (`true`), or an optional `WEBHOOK_URL` (Discord/Slack).

### 2. Launch the Full Stack with Docker Compose

```bash
# Ensure the shared reverse-proxy network exists if running with Nginx Proxy Manager
docker network create global-proxy

# Build and start RabbitMQ, Notification Service, PySpark ETL & DuckDB Dashboard
docker compose up -d --build
```

Once running:
- **Analytics Dashboard:** `http://localhost:3000`
- **Notification Service Health:** `http://localhost:4000/health`
- **RabbitMQ Management UI:** `http://localhost:15672` (`guest` / `guest`)

### 3. Trigger an On-Demand ETL Run

```bash
docker compose run --rm -e RUN_MODE=once etl
```

---

## Running the Test Suites

```bash
# 1. ETL Pipeline & PySpark Tests (inside Docker with OpenJDK 17)
docker build -t job-market-etl-test ./etl
docker run --rm -w /app/etl --entrypoint pytest job-market-etl-test tests/

# 2. Notification Microservice Tests (Node.js native node:test)
cd notification-service && npm install && npm test && cd ..

# 3. Dashboard DuckDB & Schedule API Integration Tests (Node.js native node:test)
cd dashboard/server && npm install && npm test && cd ../..
```