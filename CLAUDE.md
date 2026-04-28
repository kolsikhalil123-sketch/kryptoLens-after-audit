# KryptoLens — System Map

> **Read this first.** This is the root context for the KryptoLens workspace.
> For layer-specific rules, also read the `CLAUDE.md` inside whichever
> project folder you're working in.

## What KryptoLens is

A **Shariah-compliant (halal-only) crypto trend-prediction and trading
system**. It predicts short-term market direction for a curated list
of halal tickers, opens **long positions only** (no shorting, no
leverage by design), and executes on Kraken Pro. The system is owned
by a small team; trades use real capital, so safety posture is
"fail loud, refuse early, never trade on stale intelligence."

Three layers work together:

| Layer | Folder | Stack | Port | Role |
|---|---|---|---|---|
| ML | `KryptoLens-ML/` | Python 3, FastAPI | 8000 | Data pipeline, training, live predictions, signal emission |
| UI | `KryptoLens-UI/` | Angular 21, TypeScript 5.9 | 4200 | Data Lab, training dashboard, backtest, live monitor |
| Bot | `KryptoLens-Bot/` | C# .NET 10, ASP.NET, EF Core, Postgres | 5000 | Signal receiver, Kraken execution, trade lifecycle, reconciliation |

## Data flow (the happy path)

```
 UI (4200)
   │  (fetch/label/train actions)
   ▼
 ML API (8000) ────────► trains model bundle ────► saves to disk
   │
   │ tf_scheduler.py subprocesses — one per pinned TF
   │ fire predictions on candle-close
   ▼
 Bot /signal webhook (5000)
   │  ✓ shared secret (timing-safe)
   │  ✓ candle-freshness (default max 4h old)
   │  ✓ not-from-future (5min clock-skew grace)
   │  ✓ spread limit via fresh KrakenClient quote
   │  ✓ halal+long-only (inherited from ML)
   ▼
 Kraken Pro order ────► Postgres (trades, signals, equity snapshots)
   │
   ▼
 Workers: StopLoss (ATR-scaled), Reconciliation (15m), EquitySnapshot (15m),
          SignalEvaluation (live accuracy), DailySummary (Discord)
```

The **UI talks to both ML and Bot independently**. ML does not call the
UI; the Bot does not call ML (one-way signal push only). Each layer can
run without the other two being healthy — this is intentional.

## Shared conventions (all three layers)

- **Halal-only tickers.** The ML layer holds the source of truth and
  refuses unknown tickers. The UI's `tickers.constant.ts` must match.
  The Bot inherits through authenticated signals only — it never
  decides which tickers are tradeable on its own.
- **Long-only.** No shorts. No leverage. No margin. Any suggestion to
  add these should be escalated, not silently implemented.
- **Fail loud over fail silent** on config, schema, and auth paths.
  Silent resets to defaults have historically hidden real outages here.
- **Atomic writes** for config files (temp + rename). A crashed
  mid-write corrupts live trading.
- **Timing-safe compare** for any shared-secret check.
- **Schema versioning.** ML has `FEATURES_SCHEMA_VERSION`,
  `INDICATORS_SCHEMA_VERSION`, `LABEL_SCHEMA_VERSION` (all at v4).
  Bumping any of them is a cross-layer event — UI feature-columns
  constant must track, and retrained models must load with the new
  version gate.
- **ATR-scaled stops** are the default for customer money. Flat
  percentage stops exist as a legacy `fixed_pct` mode but should not
  be recommended for live trading on volatile altcoins.

## Where to find things

- **Architecture / how layers talk** — `docs/architecture.md`
- **Signal payload + trade flow** — `docs/data-flow.md`
- **Known open issues, cross-layer** — `docs/known-issues.md`
- **Cross-layer feature status** — `ECOSYSTEM.md`
- **Session-by-session log** — `CHANGELOG.md` (update this at the end
  of every working session)

## How to work in this repo

- **Scope every task to one layer unless the task is explicitly
  cross-layer.** Editing ML+UI+Bot in the same task is the single
  biggest source of drift here. If a change touches more than one
  layer, write a short plan in `ECOSYSTEM.md` before touching code.
- **Start from Plan Mode** (Shift+Tab twice) for anything non-trivial.
  Discuss, decide, document in a plan file, then execute.
- **Read the per-layer `CLAUDE.md`** before editing that layer. It has
  tech-specific rules that don't belong in this root file.
- **Never reintroduce deleted modules** (see per-layer notes — the ML
  layer has removed several modules that were replaced and should not
  come back: `pipeline.py`, `train.py`, `validate.py`, `test.py`,
  `utils/evaluation.py`, `utils/tcn.py`, `utils/sequence_encoder.py`,
  `live_indicators.py`, `compute_atr`, `percentile_rank_normalize`).
- **Commit per logical change**, not per session. Write a commit
  message that explains the *why*, not just the *what*. After any
  meaningful change, update `CHANGELOG.md` at the root.
- **Security-sensitive files** — `appsettings.json` (Bot),
  `live_config.json` (ML), anything containing the signal shared
  secret or Kraken API keys — are gitignored and must stay that way.
  `appsettings.exampler.json` is the committed template.

## Deployment model

All three layers deploy to the **same EC2 instance** via three
separate GitHub Actions workflows on push to `main`:

- ML → `/home/ubuntu/backend/` + `systemctl restart kryptolens-api`
- Bot → `/home/ubuntu/bot_publish/` + `systemctl restart kryptolens-bot`
- UI → `/var/www/kryptolens/` + `nginx reload`

**Pushing to main is a production deploy.** Use a branch + PR for any
change you aren't immediately willing to run against real capital.

## What's open (high level)

- Bot: trade table + signal processing issues — pending discussion,
  see `docs/known-issues.md`.
- ML: deferred security findings (F-API-1/2/3/4/5/25) are no longer
  deferrable now that the deploy workflow reaches a public EC2
  instance. Decision pending: address now or disable workflow until
  shadow trade.
- First real fetch→train→backtest validation cycle on live data —
  the edge question. Everything else is infrastructure.
