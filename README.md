# Real-Time Telemetry Processing Engine

[![CI](https://github.com/HBahadirZ/Real-Time-Telemetry-Processing-Engine/actions/workflows/ci.yml/badge.svg)](https://github.com/HBahadirZ/Real-Time-Telemetry-Processing-Engine/actions/workflows/ci.yml)

An event-driven pipeline for ingesting, processing, and visualizing real-time IoT-style telemetry. Built with async Python microservices, Redis Streams, TimescaleDB, and a React live dashboard.

## Overview

A load generator simulates many devices sending sensor data at once. The system uses **async I/O end-to-end**: producers POST compact Protobuf payloads, the API enqueues to Redis in milliseconds, a background worker validates and batch-writes to TimescaleDB, and live aggregates and anomaly alerts stream to the browser over WebSockets.

## Features

- **Fast ingestion** — `POST /telemetry` returns `202 Accepted` without blocking on the database
- **Redis Streams** — Durable buffer with a consumer group; messages are acknowledged only after the database commit
- **Batch persistence** — Worker flushes up to 500 rows per transaction into a TimescaleDB hypertable
- **Schema validation** — Pydantic v2 after Protobuf decode; invalid payloads return `400`
- **10-second windows** — Per-device and global averages over tumbling windows
- **Anomaly detection** — Temperature threshold alerts persisted and pushed live via pub/sub
- **Load simulator** — asyncio + aiohttp generator with tunable device count and concurrency
- **React dashboard** — Live chart, alert feed, and WebSocket connection stats
- **CI** — GitHub Actions: Ruff + 17 pytest cases against Redis and TimescaleDB

## Architecture

```mermaid
flowchart LR
  Gen[MockGenerator] -->|Protobuf POST| API[FastAPI]
  API -->|XADD| Redis[(Redis Streams)]
  Redis -->|XREADGROUP| Worker[Worker]
  Worker -->|batch INSERT| TS[(TimescaleDB)]
  Worker -->|PUBLISH| Live[Redis PubSub]
  Live --> WS[WebSocket]
  WS --> Dash[React Dashboard]
```

## Tech stack

Python 3.12 · FastAPI · Redis Streams · TimescaleDB · Protobuf · React · Vite · Docker Compose · UV · pytest · Ruff

## Getting started

### Prerequisites

- [Docker](https://www.docker.com/) Desktop
- [UV](https://docs.astral.sh/uv/)
- [Node.js](https://nodejs.org/) 20+ (dashboard)

### Quick start

```bash
git clone https://github.com/HBahadirZ/Real-Time-Telemetry-Processing-Engine.git
cd Real-Time-Telemetry-Processing-Engine

uv sync --all-groups
cp .env.example .env
docker compose up -d --build
```

| Service | URL |
|---------|-----|
| API | http://localhost:8000 |
| Health | http://localhost:8000/health |
| WebSocket | ws://localhost:8000/ws/live |
| Dashboard (dev) | http://localhost:5173 |

### Generate telemetry

```bash
uv run python -m generator.main --devices 100 --rate 2 --batch-size 1
```

### Dashboard

```powershell
cd dashboard
npm install
npm run dev
```

### Regenerate result charts

After ingesting data (requires TimescaleDB with rows):

```bash
make visuals
```

## Testing

**17 tests** — unit, integration, ingestion (with lifespan), end-to-end pipeline, and worker consumer.

```bash
docker compose up -d redis timescaledb
uv run pytest -v
uv run ruff check src tests
```

## Results

Numbers from local runs against the full Docker stack over about 20 minutes, read from TimescaleDB by `make visuals` and saved in [`results/summary.json`](results/summary.json).

### Measured outcomes

| Metric | Value |
|--------|-------|
| Raw events stored | **124,940** (about 107 per second on average) |
| Unique device IDs | **107** |
| Aggregate rows stored | **46,036** |
| Temperature anomalies (85 °C threshold) | **16,174** |
| Mean temperature | **56.4 °C** |
| Test suite | **17 / 17 passed** |

### Capabilities delivered

| Area | Outcome |
|------|---------|
| Ingest path | Protobuf → Redis only; no DB on the hot path |
| Accept latency | A test fails if the median accept time reaches 500 ms |
| Durability | Consumer group + ACK after commit |
| Analytics | 10s tumbling windows → `telemetry_aggregates` |
| Operations | Anomalies in DB + live WebSocket push |
| API errors | Malformed Protobuf returns `400 Bad Request` |

### Visualizations

Dark-theme charts generated from **live TimescaleDB data** (`make visuals`):

**Pipeline summary** — totals and data flow.

![Pipeline summary](results/figures/pipeline_summary.png)

**Temperature trend** — per-minute average with std-dev band and 85 °C alert line.

![Temperature over time](results/figures/temperature_timeseries.png)

**Global aggregates** — average temperature per 10-second window.

![Global aggregates](results/figures/global_aggregates.png)

**Anomalies by device** — devices exceeding the temperature threshold.

![Anomalies by device](results/figures/anomaly_by_device.png)

**Ingest volume** — top devices by event count.

![Device event distribution](results/figures/device_distribution.png)

**Status codes** — distribution of ingested HTTP status fields.

![Status codes](results/figures/status_codes.png)

## Project structure

```
.github/workflows/   CI
dashboard/           React UI
migrations/          TimescaleDB schema
results/figures/     Output charts
scripts/             generate_visuals.py
src/common/          Config, Protobuf, schemas, DB
src/generator/       Mock producer
src/ingestion/       FastAPI + WebSocket
src/worker/          Stream consumer
tests/               pytest suite
```

## Configuration

See [`.env.example`](.env.example) for all variables. Key settings: `REDIS_URL`, `DATABASE_URL`, `BATCH_SIZE`, `TEMP_ALERT_C`, `WINDOW_SECONDS`.

## Design decisions

- **Async I/O** — One event loop, many concurrent connections; no thread-per-request overhead.
- **Protobuf** — Compact wire format vs JSON at scale.
- **Redis Streams** — Consumer groups, pending entries, ACK semantics.
- **Batch inserts** — Bulk writes to PostgreSQL/TimescaleDB.
- **Backpressure** — Worker backs off and delays ACKs when the DB or buffer is saturated.

## Known limitations

- If a worker crashes, the messages it had read but not acknowledged stay pending. Nothing reclaims them yet (`XAUTOCLAIM` would).
- Anomalies and aggregates are written before the raw batch is committed, so a retry can store them twice.
- The simulator draws temperatures uniformly from 18 to 95 °C, so about 13% of events are anomalies by design.

## Contributing

PRs welcome. Run `uv run pytest` and `uv run ruff check src tests` before submitting.
