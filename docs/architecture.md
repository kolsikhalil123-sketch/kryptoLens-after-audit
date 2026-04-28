# Architecture

## Components

```
┌─────────────────────────┐
│  UI  (Angular 21)       │
│  :4200                  │
│                         │
│  Data Lab, Model,       │
│  Backtest, Live,        │
│  Trades, Bot Config     │
└────────┬────────┬───────┘
         │        │
  HTTP   │        │  HTTP
         │        │
         ▼        ▼
┌────────────────┐ ┌────────────────┐
│  ML API        │ │  Bot API       │
│  (FastAPI)     │ │  (ASP.NET)     │
│  :8000         │ │  :5000         │
│                │ │                │
│  + subprocess  │ │  + EF Core     │
│  tf_scheduler  │ │  + Postgres    │
└───────┬────────┘ └───────▲────────┘
        │                  │
        │  HTTP POST       │
        │  /signal         │
        │  (shared secret) │
        └──────────────────┘

                     ┌───────────────┐
                     │  Kraken Pro   │◄─── KrakenClient (Bot)
                     └───────────────┘

                     ┌───────────────┐
                     │  Binance      │◄─── binance_live.py (ML)
                     │  (public data)│
                     └───────────────┘
```

## Process model

- **ML**: one FastAPI process (`uvicorn api:app`), plus **N child
  subprocesses** — one per pinned timeframe in `live_config.json`.
  `api.py` spawns and kills these when the config changes. Each
  child runs `tf_scheduler.py` and is responsible for its own TF's
  candle-close predictions.
- **UI**: Angular dev server in development; static files behind
  nginx in production. No server-side runtime.
- **Bot**: one ASP.NET process. Hosted services run in-process:
  - `StopLossWorker` (continuous polling)
  - `SignalEvaluationWorker` (continuous)
  - `ReconciliationWorker` (15-minute pass)
  - `EquitySnapshotWorker` (15-minute pass)
  - `DailySummaryService` (daily)

## Communication

All layer-to-layer traffic is HTTP/JSON. There is **no message
queue**, **no shared database between layers**, and **no direct
DB access from the UI**.

- UI → ML: REST + SSE (server-sent events for training progress)
- UI → Bot: REST
- ML → Bot: REST webhook to `/signal` (only direction ML speaks
  to Bot; Bot never calls ML)
- ML → Binance: outbound REST for OHLCV and supplementary data
- Bot → Kraken Pro: outbound signed REST via `KrakenClient`
- Bot → Discord: outbound webhook for notifications

## Independence

Each layer can run without the other two being healthy:

- ML can fetch data, train, and backtest with the UI down.
- UI degrades gracefully when ML or Bot is unreachable (displays
  connection errors, doesn't crash).
- Bot continues managing existing positions, reconciling state,
  and enforcing stops even if ML is down. New signals simply
  don't arrive.

This is intentional. Do not add coupling between layers (e.g.
"Bot reads ML model files directly") — it would destroy the
ability to deploy and restart them independently.

## State

- **ML state**: on-disk. `models/` (trained bundles),
  `live_config.json` (scheduler state + bot webhook config),
  `signals/` (emitted signal history), `data/` (datasets), plus
  `catboost_info/` (training telemetry — gitignored).
- **UI state**: in-memory only, per session. Refreshing the page
  loses unsaved work in Data Lab. By design — persistence happens
  via ML/Bot APIs.
- **Bot state**: Postgres. Every entity is persisted. Restarting
  the process never loses trade, signal, or equity history.

## Deployment topology

Production is currently a **single EC2 instance** running all
three services:

- `kryptolens-api.service` (systemd) — ML on :8000
- `kryptolens-bot.service` (systemd) — Bot on :5000
- `nginx` — serves UI static files from `/var/www/kryptolens` and
  reverse-proxies `/api/*` → :8000 and `/bot/*` → :5000 (if that
  setup is in place; otherwise UI env vars point to the domain
  with explicit ports)

Postgres runs on the same instance for now. If that changes, the
connection string in `appsettings.json` is the only file that needs
to be updated.

## What isn't here (and why)

- **No Kafka / RabbitMQ / Redis.** The signal rate is low (one per
  TF per candle close), and Bot's Postgres is fine for at-once
  processing. Adding a broker would add failure modes without
  solving a real bottleneck.
- **No microservice mesh.** Three services is not microservices.
  The boundaries are along language lines (Python ML, TS UI, C#
  Bot) because those are the right tools for each job.
- **No auth between layers beyond the signal secret.** The ML API
  is currently permissive (see security notes in ML CLAUDE.md).
  Tightening this is an open decision.
- **No multi-user.** Single operator. Adding user accounts would
  be a rewrite.
