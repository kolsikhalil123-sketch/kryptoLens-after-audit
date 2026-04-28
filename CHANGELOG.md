# Changelog

> Session-by-session log of what changed, at the workspace level.
> One entry per working session. Update this **before ending a
> session**. Single-layer nitty-gritty belongs in commit messages;
> this file is the narrative.

Format: newest on top. Use the headings `ML:`, `UI:`, `Bot:`,
`Cross:` under each date to make it scannable.

---

## 2026-04-28

**Cross:** Honest backtest delivered, infrastructure cleanup batch,
security findings closed, bot signal flow validated end-to-end via
synthetic probes. Model itself remains the open question — current
batch has no edge in P&L terms (max conf 0.54, WR 20-33% across
floors). Modeling decisions deferred to a separate session.

**ML:**
- **F-API-BT-MODEL-1/2 (critical)**: backtest entry/exit was driven
  by EMA-alignment labels for months, not the model. Three different
  1h models all returned identical $1.18B / 74.8% WR because EMA
  crossover doesn't depend on the model. Rebuilt entry to use
  `prob_up >= 0.5` (matches `live_predictor.py:181`), with
  `set_size = (confidence < conf_thresh)` as the singleton-vs-abstain
  flag, and `in_position` state instead of label transitions.
- **F-API-BT-MINCONF-1**: manual `min_confidence` floor on the
  backtest endpoint. Lets operators test whether the model has edge
  on its high-confidence calls without retraining. Added UI input
  next to Raw mode in the Backtest tab.
- **F-API-LBL-TB-1**: triple-barrier params (`forward_bars`,
  `atr_mult_up/down`) are now overridable via `/labels/preview-swing`
  and `/data/batch-relabel`. Replaced the dead EMA-alignment params
  in the Data Lab Labels section (`min leg`, `min %`) — those didn't
  reach training.
- **F-API-LBL-META-1**: `/data/batch-relabel` writes a
  `labeler_meta.json` sidecar per dataset capturing the actual
  labeler params used. `pooled_pipeline` reads this at training time
  to size embargo correctly when the operator overrides horizon.
- **F-PP-IMPUTE-FAIL-LOUD-1**: `prepare_pooled_features` splits
  missing features into required vs optional (`OPTIONAL_FEATURE_COLS`
  for macro/HTF/futures). >=10% required missing now raises
  `ValueError` instead of silent zero-imputation.
- **F-API-2-FIX**: `_ALLOW_UNAUTH` is env-driven (`CRYPTOLENS_ALLOW_
  UNAUTH=1` for local). Server fails loud at import if neither
  `CRYPTOLENS_API_KEY` nor the dev escape hatch is set.
- **F-API-3-FIX**: `/upload-bundle` zip-slip hardened — resolved-path
  containment check; any escape attempt rejects the whole upload.
- **F-API-4/5-FIX**: `/files/...` path traversal closed via shared
  `_safe_resolve` helper with allowlist regex `[A-Za-z0-9._-]`.
- F-API-1 (duplicate CORS) and F-API-25 (CORS string concat) verified
  already resolved in an earlier batch — moved to Resolved.

**UI:**
- **F-UI-CLEAN-1**: removed Test & Validate and Run tabs from Data
  Lab. Pooled training has been the only path for weeks; those tabs
  were stale shells. Killed ~330 lines of dead SCSS, ~250 lines of
  dead TS state/methods, removed orphaned `predictions/` feature
  folder, removed `PipelineState`/`PhaseState`/`cancelRun`/
  `resetState` from `pipeline.service.ts` (only used by the deleted
  tabs).
- **F-UI-LBL-TB-1**: new triple-barrier param controls in Data Lab
  Labels section (`horizon`, `atr↑`, `atr↓`). Both the preview and
  batch-relabel buttons send these. `↺ defaults` reads from the
  TF_SWING_DEFAULTS table mirrored from `utils/swing_labeler.py`.

**Bot:**
- **F-BOT-RUNKEY-1**: `BacktestService.BuildRunKey` now hashes the
  signal stream (SHA-256 of count + ticker/tf/direction/timestamp/
  confidence per signal) into the cache key. Pre-fix, two ML runs
  with different `min_confidence` floors produced identical runKeys,
  causing the bot to serve cached prior-floor results.
- **F-BOT-EVAL-FIFO-1**: `SignalEvaluationWorker` evaluates oldest
  unresolved signals first instead of newest. Pre-fix, under high
  signal volume the candidate window (120) filled with recent
  signals (which haven't elapsed their horizon and just `continue`),
  while older unresolved signals starved out forever and never got
  scored — biasing the live-accuracy aggregation and the
  model-degradation gate.
- Synthetic end-to-end probe of `/signal` confirmed all 8 paths
  behave correctly: auth pass/fail, freshness, future-skew, abstain
  (`set_size>=2`), idempotent dedupe, no-open-trade-on-Down,
  unknown-direction, invalid-payload. The earlier session's fixes
  (`F-BOT-SHADOW-1`, `F-BOT-DUP-1`, `F-BOT-STOP-1`, `F-BOT-RECENT-1`)
  appear to have closed the previously-flagged "signal processing
  issues."

**Workflow:**
- `KryptoLens-ML/.github/workflows/deploy-ml.yml`: replaced the
  `*.py` shell-glob with an explicit allowlist of 9 production
  modules. The old glob was auto-deploying `test_indicators_parity
  .py` and `test_integration_signal_flow.py` to EC2.

---

## 2026-04-27

**Cross:** First full-pipeline real-data round complete. Lag-fixed
macro layer trained at all six TFs × forward/triple. 4h triple
landed at 0.581 val acc (down from leaky 0.744 — confirms the
~17pp delta was the same-day macro look-ahead). 1h triple/forward
both ~0.62 — strongest TF. 1d weak at both labelings; 30m triple
has class-imbalance collapse (F1=0.35). The first real
fetch→train→backtest cycle on live data is **still not done** —
the only backtest in `bot.log` (`win=90.4% sharpe=7.5`) was on the
leaky-macro-era model and is invalid. Need a fresh backtest on a
lag-fixed model before the validation milestone closes.

**ML:**
- F-PP-MACRO-LAG-1: macro join shifts back by 1 UTC day so candles
  on day D see day D-1's macro values. Same-day attachment was
  leaking 6–21h of future info (SPY closes 21:00 UTC, CB premium
  aggregates full-day flows). The 4h triple jump from 0.575 to
  0.744 was entirely this leak; with the lag it lands at 0.581.
- F-PP-MACRO-2: per-ticker macro key normalization. Pipeline
  iterates `ticker_id = 'BTC'` (`ds_id.split('_')[0]`) but the
  macro per-ticker CSV stores `'BTCUSDT'`. Strip USDT/USDC/USD
  suffix once before comparing — every per-ticker merge now hits.
- F-PP-MACRO-OPT-1: `use_macro_features` and `preset_name` plumbed
  through `run_pooled_pipeline` → run_meta → `/models` and
  `/runs` responses. Per-run toggles let the operator A/B test
  macro contribution and preset-family effect. Stamped on
  saved-model card pills.
- F-FEAT-OPTIONAL-1: macro/HTF/futures-positioning columns
  excluded from `drop_warmup_rows` "required" set. Without this,
  pre-2019 rows (where macro is NaN) cascade-dropped train pool
  to ~7 rows → "No labeled rows found" crash. With it, a
  6,096-row 1d pool retains ~5,400.
- F-PP-STDOUT-UTF8 + F-PP-ERR-1: pooled_pipeline forces UTF-8 on
  stdout/stderr at module load; error handler ASCII-encodes the
  traceback before write. Was: a `~=` Unicode print at
  `normalizer.py:94` raised `UnicodeEncodeError` on Windows
  cp1252; the error-handler print of the traceback contained the
  same character and re-crashed; pipeline thread died silently.
  Class fix prevents recurrence on any future non-ASCII print.
- `normalizer.py`: replaced `≈` with `~=` and em-dash with `-` in
  the two print statements that fired during fit.
- F-API-FAV-1: `PATCH /models/{fingerprint}/meta` accepts
  `{favorite, note}`, writes both `models/{fp}/run_meta.json` and
  `results/{fp}/run_meta.json`. Added `PATCH` to CORS
  `allow_methods` (preflight was 400-ing). `/models` GET echoes
  both fields explicitly.

**UI:**
- F-UI-PILL-2/3: dropped redundant `train:` pill across all
  surfaces (data-lab, backtest dropdown, backtest previous runs,
  Model tab) — triple/forward share identical training procedure;
  only the labels file differs. `lbl:` is the single meaningful
  axis. Compact tag now `[labels · preset±macros]`.
- TF_PRESETS_OLD + TF_PRESETS_NEW + `getTfPreset(family, tf)` in
  `pipeline.service.ts`. Old preset family (heavier reg, depth 3)
  restored alongside new (looser reg, depth 4). Operator picks
  via Old/New toggle in train tab. Default = new; switching
  re-applies the active TF immediately so param fields reflect
  the new family.
- Macro toggle (On/Off) + Preset toggle (Old/New) in the train
  action bar; sent as `use_macro_features` and `preset_name` in
  the train payload.
- Saved-model card pills: `lbl:`, `preset: old/new`,
  `macros: on/off`. Yellow border + ★ for favorited rows.
- Favorite + note: ★/☆ button + inline editable note on each
  saved-model row in BOTH Data Lab Train tab and Model tab.
  Click-to-edit, Enter/blur saves, Esc cancels. Backend persists
  in run_meta.json. Service: `pipeline.toggleFavorite(fp, value)`,
  `pipeline.setNote(fp, note)`.
- Model tab: favorites-first sort + "★ Favorites only" filter
  toggle (Model tab only — Train tab list deliberately unsorted
  so working comparisons stay visible).
- Model tab sidebar restructured to mirror the Data Lab card:
  line 1 = interval + cache + F1 + acc; line 2 = pills; line 3 =
  date (now reads `timestamp || created_at` so pooled runs format
  correctly — was showing "Invalid Date").
- F-UI-CLEAN-1 (Train tab cleanup):
  - Removed Config Sets section (replaced by Old/New preset toggle).
  - Removed TF Preset chip row (replaced by toggle that
    re-applies the active TF).
  - Algorithm selector + Sequence Encoder + all 11 hyperparam
    sliders + EMA filter all collapsed into a "⚙ Advanced" modal.
    Algorithm locked to `ensemble` in `DEFAULT_PARAMS`; the modal
    exposes the override.
  - Both duplicate EMA-filter checkbox blocks removed from main
    view; single toggle lives in the Advanced modal.
- Backtest tab: dropdown options + Previous Runs sidebar tag
  format updated to `[labels · preset±macros]`.

**Bot:** No code changes. `bot.log` contains a `[BACKTEST] Done:
trades=114 win=90.4% sharpe=7.5` line — that run was on the
leaky-macro-era model; do not trust the numbers. Worth deleting
from the Previous Runs sidebar.

---

## 2026-04-26

**Cross:** Added the macro feature layer end-to-end. New shared
files at `data/_macro/global_daily.csv` (date-keyed) and
`data/_macro/coinglass_perticker.csv` (date+ticker keyed) joined
into pooled training at load time. Per-ticker OHLCV CSVs
untouched — macro is purely additive. Schema bumped 5 → 6.

**ML:**
- New file `utils/macro_fetch.py` (~530 lines). Fetchers for:
  - Yahoo Finance (SPY, QQQ, ^VIX, GC=F daily closes; free, no
    auth)
  - DeFiLlama (Ethereum + Solana TVL, total stablecoin mcap; free)
  - CoinGlass v4 Hobbyist tier ($29/mo): BTC ETF flow, ETH ETF
    flow, Coinbase Premium Index globals; per-ticker aggregated
    OI, OI-weighted funding, LS ratio, top-trader account/position
    ratio, aggregated liquidations long/short.
  - Stubbed (Hobbyist-gated): BTC dominance (`401 Upgrade plan`),
    BTC/ETH exchange netflow (returned empty data).
- `_cg_throttle()` — module-level pacing at 3s between every
  CoinGlass call (configurable via `COINGLASS_MIN_INTERVAL`).
  Body-level `code:"429"` retry with 8/16/32/64s backoff.
- F-MACRO-PARTIAL-1: `refresh_macro_data(sources=...)` accepts a
  list of sources; merges into existing CSVs instead of
  overwriting. Refreshing one provider preserves the others' data
  on disk.
- F-PP-MACRO-1: pooled_pipeline left-joins both macro CSVs onto
  each ticker's frame after the labels join. Daily values
  forward-fill into intraday candles within each ticker.
- F-PP-CALIB-1: `IsotonicRegression` calibrator fit on OOF meta
  probabilities (leak-free), applied to val/test probabilities,
  persisted as `meta_calibrator.joblib`. Stretches squashed
  meta-stacker outputs toward the extremes so threshold buckets
  populate. Live predictor loads + applies it.
- F-PP-THR-1: `TEST_THRESHOLDS` lowered from `[0.55..0.80]` to
  `[0.51, 0.52, 0.53, 0.55, 0.60, 0.65]`. The pooled meta
  clusters near 0.5; the new floor surfaces what happens at the
  natural decision boundary.
- F-API-LMODE-3: triple_barrier wired up (501 gate removed). The
  labeler implements it; the gate was stale. Plumbed
  `canonical_label_mode` through `run_pooled_pipeline` so
  run_meta stamps the right three-valued `label_mode`.
- F-API-STDOUT-UTF8: `sys.stdout.reconfigure(encoding='utf-8')`
  at api.py module load. Class fix for Unicode-print crashes
  (the `→` in `/pipeline/run-pooled` log line was crashing the
  request with cp1252 stdout).
- F-PP-TS-1: `prepare_pooled_features` returns timestamps Series
  aligned with X/y. Was: `train_pool.loc[y_train.index,
  'timestamp']` `KeyError`'d because train_pool had duplicated
  per-ticker indices while y_train.index was a clean RangeIndex.
- F-PP-MEM-1: removed full `df.copy()` in
  `prepare_pooled_features` in favor of `df.assign()`. The 5.5
  GiB consolidation crash on the 15m pool came from there.
- F-API-SSE-HEARTBEAT: SSE `event_stream` no longer dies on 60s
  silence. `queue.Empty` now emits `: keepalive\n\n` and
  continues. Was killing the UI progress display while training
  quietly fitted normalizer in the background.
- New endpoints: `POST /data/macro/refresh` (sources +
  ticker_ids optional), `GET /data/macro/status`.
- `FEATURES_SCHEMA_VERSION` bumped 5 → 6.

**UI:**
- `feature-columns.constant.ts` schema bumped 5 → 6; comment
  explains macro features are not in the UI export list (joined
  backend-side).
- `pipeline.service.ts` schema bumped 5 → 6.
- `dataset-export.service.ts` schema bumped 5 → 6.
- Macro refresh button family in Fetch Data tab: 🌐 Yahoo, 🦙
  DeFiLlama, 📊 CoinGlass globals, 🎯 CoinGlass per-ticker, ⚡
  All. Each is a partial refresh (existing data preserved on
  disk) — only the per-source columns get rewritten. Tab moved
  from Labels tab to Fetch Data tab per operator workflow.

**Bot:** No changes. Out of scope today.

---

## 2026-04-25

**Cross:** Schema v5 bump. Dropped CoinGecko-derived columns
(`btc_dom`, `btc_dom_delta_24h`, `total_mcap_usd`,
`total_mcap_delta_3d`) — no free historical source serves them
post-2025 (Demo tier 365-day rolling, Pro-only on the global
endpoint, CoinPaprika + CoinCap v2 + Messari free all unsuitable).
Columns were 0% populated in saved CSVs since the audit; removing
them stops the silent zero-imputation noise.

**ML:**
- F-FEAT-WARMUP-1: `drop_warmup_rows` requires column when tail
  coverage is `>= 10%`, not just `>= 1` non-NaN. The old
  `.notna().any()` test was catastrophic for derived columns off
  sparse upstream data (e.g., `oi_volume_ratio` from Binance
  futures OI's 30-day retention). A single spurious 0.0 at a
  tail timestamp marked the whole column required and `dropna`
  wiped 99%+ of train rows for older tickers (VET/ETC/OCEAN/XLM).
  Symptom was "unknown ticker(s) in val/test" at val prepare time.
- `utils/supplementary.py`: `fetch_coingecko_historical` is now a
  no-op stub returning empty dicts. Schema v5 doesn't write the
  CoinGecko cols to CSV; the function stays as a one-line print
  so the supplementary pipeline runs to completion.
- F-PP-LMODE-1: `label_strategy` parameter on
  `run_pooled_pipeline` (`'triple' | 'forward' | 'ema' | ''`).
  Picks which `labels_{strategy}.csv` file to load — independent
  of `use_forward` boolean. Operator can train forward-return
  mode on triple-barrier labels.
- F-API-LMODE-1: `/pipeline/run-pooled` `PooledTrainRequest` now
  declares `label_mode` and `label_strategy`. Previously pydantic
  silently dropped the fields and triple_barrier requests fell
  through to EMA path while run_meta claimed forward-return.
- F-API-LMODE-2: `/data/batch-relabel` writes
  `labels_{strategy}.csv` per requested strategy. Triple was
  silently being stuffed into `labels_ema.csv` before.
- F-PP-MINROWS: `MIN_LABELED_TRAIN = 500` filter excludes tickers
  with too few labeled train rows (POL/TON/ZRO/etc had 130–220).
  Keeps encoder + normalizer + OOF stack working on the same
  trimmed basket.
- F-API-SAVE-4: `/data/save` writes per-strategy
  `labels_{strategy}.csv` alongside the inline label column in
  train/validate/test CSVs.

**UI:**
- F-UI-CG-DROP: `feature-columns.constant.ts → SUPPLEMENTARY_COLUMNS`
  no longer lists `btc_dom`, `btc_dom_delta_24h`,
  `total_mcap_usd`, `total_mcap_delta_3d`.
- F-LAB-EMA-DROP: EMA alignment label mode removed from UI's
  Label Mode picker. Leaky-by-construction; replaced by
  triple-barrier in production paths. Legacy datasets that still
  hold a `labels_ema.csv` remain readable but new labels can no
  longer be created from this UI.
- Removed FLR / KAS / MNT from `tickers.constant.ts`. Failed
  OHLCV fetch across every TF — upstream source has no usable
  history. Now 54 halal tickers.
- `data-lab.component.ts`: `labelMode` default `'triple_barrier'`,
  `useEmaFilter` default `false`, `labelStrategy` is `'triple' |
  'forward'` (EMA dropped from selectable options).

**Bot:** No code changes. Bot warnings cleanup:
  - F-BOT-CFG-1: `Id == 1` filter on single-row `bot_config` /
    `paper_account` reads to silence EF #10103 warnings in
    `ConfigService`, `MonitorController`, `PaperTradeService`,
    `EquitySnapshotWorker`, `ReconciliationWorker`.
  - F-BOT-KRAKEN-1: `KrakenNotConfiguredException` sentinel +
    `AreCredentialsValid()` Base64 check in `KrakenClient`.
    `EquitySnapshotWorker` and `ReconciliationWorker` catch it
    silently when API keys aren't set; FormatException
    stack-trace spam stops.

---

## 2026-04-23

**Cross:** Initial Claude Code workspace setup. Added root
`CLAUDE.md`, per-layer `CLAUDE.md` for ML / UI / Bot,
`ECOSYSTEM.md` tracker, this `CHANGELOG.md`, `FIRST_SESSION_PROMPT.md`,
`docs/architecture.md`, `docs/data-flow.md`,
`docs/known-issues.md`, and `.claude/settings.json`.

Captured audit-final state for ML (175 tests green, 5 batches +
hotfixes applied). Carried over user-flagged open items: Bot Trade
table issues, Bot signal-processing issues, deferred ML API
security findings.

**ML:** No code changes.

**UI:** No code changes.

**Bot:** No code changes.

---

## Template for future entries

```
## YYYY-MM-DD

**Cross:** _Only fill in when a change spans layers or touches ECOSYSTEM.md._

**ML:**
- _What changed, in one line._
- _Safety-critical change? Note before/after threshold values._
- _Tests run: ___

**UI:**
- _What changed._
- _Any new environment.ts keys? Any constants bumped?_

**Bot:**
- _What changed._
- _Migration added? Name and purpose._
- _Circuit breaker / spread limit / stop-loss changes: before → after._

**Decisions:**
- _Any design choices made that should outlive this session._

**Deferred / TODO:**
- _Anything noticed but not fixed here — with the reason._
```
