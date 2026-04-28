# KryptoLens — Ecosystem Tracker

> Cross-layer features and their status. Update this whenever a
> feature spans more than one layer. Single-layer work belongs in
> `CHANGELOG.md`, not here.

## How to read this

- **✅ Done** — shipped and verified in all relevant layers.
- **🚧 In progress** — one or more layers started, not all.
- **⚠️ Drift risk** — done in one layer but requires coordination
  with another that hasn't been updated.
- **📋 Pending** — agreed-on but not started.
- **🔴 Blocked** — needs a decision.

---

## Shipped features (cross-layer, done)

| Feature | ML | UI | Bot | Status |
|---|---|---|---|---|
| Halal-only ticker enforcement | Source of truth (refuse unknown) | `tickers.constant.ts` mirrors ML | Inherited via authenticated signals | ✅ |
| Long-only positions | Labels only long entries | UI has no short controls | `SignalController` only handles `Direction == "buy"` | ✅ |
| Shared-secret signal auth | `bot_webhook_secret` in `live_config.json` | n/a | `Signal:SharedSecret` in `appsettings.json`, timing-safe compare | ✅ |
| Stale signal rejection | Emits `candle_ts` in payload | n/a | Rejects when age > `StaleSignalMaxSeconds` (4h default) | ✅ |
| Future signal rejection | Emits `candle_ts` | n/a | Rejects when age < -300s (clock skew) | ✅ |
| Fresh spread check | n/a | n/a | Bot queries Kraken live book against `SpreadLimitPct` (0.5%) | ✅ |
| ATR-scaled stops | ATR is a feature | n/a | `stop_loss_mode="atr_scaled"` default, floor 1.5% / ceiling 12% | ✅ |
| Schema versioning (v6) | `FEATURES_SCHEMA_VERSION=6` (macro layer); indicators v4, labels v3 | `feature-columns.constant.ts` mirrors v6; `pipeline.service.ts` and `dataset-export.service.ts` stamp v6 | n/a (signals are version-agnostic) | ✅ |
| Paper trading parity | n/a | `paper` endpoints exposed | `PaperTradeService` mirrors `TradeService` | ✅ |
| Reconciliation blocking | n/a | Surfaces via `/monitor/reconciliation` | `ReconciliationWorker` blocks new trades on drift | ✅ |
| Kill switch | n/a | `bot-config` surfaces the toggle | Latest migration; checked before opening new trades | ✅ |
| Triple-barrier labels (production default) | `swing_labeler.py:_triple_barrier_labels` (mode='triple_barrier'); writes `labels_triple.csv` via `/data/batch-relabel` | Label Mode picker default = triple-barrier; EMA alignment dropped from UI | n/a | ✅ |
| Per-strategy label files | `labels_forward.csv` / `labels_triple.csv` written by `/data/save` and `/data/batch-relabel`; pooled pipeline left-joins by `label_strategy` parameter | `Train using labels` selector collapsed into a single picker; train payload sends `label_strategy` | n/a | ✅ |
| Macro feature layer (Yahoo + DeFiLlama + CoinGlass) | `utils/macro_fetch.py` writes `data/_macro/global_daily.csv` and `data/_macro/coinglass_perticker.csv`; `pooled_pipeline` left-joins both with **1-day lag** to prevent same-day look-ahead | Per-source refresh buttons in Fetch Data tab (Yahoo / DeFiLlama / CoinGlass globals / CoinGlass per-ticker / All); `use_macro_features` toggle in train tab | n/a | ✅ |
| Isotonic meta-learner calibration | `IsotonicRegression` fit on OOF meta probabilities, applied to val/test/live predictions; persisted as `meta_calibrator.joblib` | Inherits via the run_meta `conformal_threshold` shift | n/a | ✅ |
| Per-run preset family (Old / New) | `preset_name` plumbed through `run_pooled_pipeline` → run_meta → `/models` | `TF_PRESETS_OLD` and `TF_PRESETS_NEW` both exported from `pipeline.service.ts`; Preset toggle in train action bar | n/a | ✅ |
| Saved-model favorite + note | `PATCH /models/{fingerprint}/meta` writes `favorite`/`note` to run_meta; CORS allows `PATCH` | ★/☆ button + inline note row on Data Lab Train list and Model tab; favorites-first sort + "★ Favorites only" filter on Model tab | n/a | ✅ |
| Saved-model card pills | `/models` echoes `label_strategy`, `preset_name`, `use_macro_features`, `favorite`, `note` | `lbl: triple/fwd/ema`, `preset: old/new`, `macros: on/off` pills across Train list, Model tab, Backtest dropdown | n/a | ✅ |

## In progress / drift risk

_Nothing currently in progress. Add entries as cross-layer work is
kicked off._

## Pending (agreed but not started)

| Feature | Notes | Owner |
|---|---|---|
| Fail-loud on >10% missing features during training | Soft concern from ML audit. Cheap change, meaningful guard. Not started. | ML |
| Threshold-aware error handling in `run_pooled_pipeline` | Don't swallow exceptions in scripted/background runs | ML |
| First live fetch→train→backtest validation cycle | **Partially done — fetch + train + macro-aware retrain shipped 2026-04-26/27. Backtest leg still pending: the only run in `bot.log` was on the leaky-macro-era model and is invalid. Need a fresh backtest of a lag-fixed candidate (e.g. 1h triple) to close this milestone.** | cross-cutting |
| Nightly live-vs-backtest parity job | Post-shadow-trade item. Compares live signal outcomes to a same-period replay backtest to detect drift. Not implemented. | cross-cutting |
| BTC dominance + exchange netflow restore | Stubbed at Hobbyist tier (`401 Upgrade plan` / empty data). Requires CoinGlass Standard tier ($299/mo) or alternate free source. | ML |

## Blocked / decisions pending

| Item | Blocked on |
|---|---|
| ML API security findings F-API-1, F-API-2, F-API-3, F-API-4, F-API-5, F-API-25 | Decision: address now vs. disable deploy workflow until shadow trade. The workflow reaches a public EC2 host, so "local-only dev" justification no longer applies. |
| Bot `Trade` table issues | Discussion with user — do not patch autonomously. |
| Bot signal-processing issues | Discussion with user — do not patch autonomously. |

---

## Changelog for this file

| Date | Change |
|---|---|
| 2026-04-23 | Initial creation; captures audit-final state and user-flagged open items. |
| 2026-04-25 | Triple-barrier labels + per-strategy label files added as shipped cross-layer features. Schema row updated to v5. |
| 2026-04-26 | Schema row bumped to v6. Macro feature layer + isotonic calibration added as shipped cross-layer features. |
| 2026-04-27 | Per-run preset family, saved-model favorite + note, saved-model card pills added as shipped cross-layer features. Validation milestone marked partially done — fetch + train completed; backtest leg still pending on lag-fixed model. |
