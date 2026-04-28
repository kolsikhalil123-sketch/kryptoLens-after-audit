# Known Issues

> Living document. Every item here should have a status and,
> ideally, an owner and a plan. When an issue is resolved, move
> it to the "Resolved" section at the bottom and keep the entry
> (do not delete) — the history is useful.

## Open — needs discussion before any fix

### Bot: Trade table issues

**Status:** User-flagged open item. **Do not patch autonomously.**

**What we know:**
- The `Trade` entity is defined in
  `KryptoLens-Bot-main/TradingBot/Data/Entities.cs`.
- It's read/written by `TradeService.cs`,
  `PaperTradeService.cs`, `BacktestService.cs`,
  `ReconciliationWorker.cs`, `SignalEvaluationWorker.cs`, and
  `TradesController.cs`.
- Recent migrations touching it: `Sev1Fields`,
  `PaperTradingParity`, `AddSimulatedStopsMethod`,
  `AddSignalOutcomes`, `AddReconciliationBlock`, `AddKillSwitch`.
- The specific problem symptoms have not been described yet.

**Next step:** User will describe the symptoms. Until then, any
change here is speculative and risky.

### Bot: Signal processing issues

**Status:** User-flagged open item. **Do not patch autonomously.**

**What we know:**
- The flow is `SignalController.ReceiveSignal` →
  `ConfigService.GetAsync` → `KrakenClient` (for spread) →
  `TradeService.OpenTradeAsync`.
- All SEV-1 checks (auth, freshness, future, spread, halal
  inheritance) are documented as present per the SEV-1 comments
  in the file header.
- The specific symptoms have not been described yet.

**Next step:** Same as above — need symptom description first.

---

## Open — decision pending

_(Security findings F-API-1..5 and F-API-25 moved to Resolved on
2026-04-28 — see bottom of this file.)_

---

## Open — soft concerns (known-long-term, not urgent)

_(ML: Silent feature imputation — resolved 2026-04-28, see bottom.)_

_(ML: `run_pooled_pipeline` swallowing exceptions — resolved
2026-04-28, see Resolved.)_

---

## Open — validation milestone

### First real fetch → train → backtest cycle on live data

**Status:** Not yet done.

**Why it matters:** Everything else is infrastructure. The real
question — "does this model have any predictive edge?" — is
answered by one full cycle on real data with the audited
pipeline. Until that cycle produces a result, the shadow-trade
decision has no data behind it.

**Blockers:** None from the ML side. The pipeline is green.

---

## Resolved

### 2026-04-28 — ML security findings F-API-1..5 + F-API-25

- **F-API-1** (duplicate CORS middleware) — already resolved in an
  earlier batch. Verified: only one `app.add_middleware(CORSMiddleware…)`
  call in `api.py`.
- **F-API-2** (hardcoded `_ALLOW_UNAUTH = True`) — fixed: now reads
  `CRYPTOLENS_ALLOW_UNAUTH` env var, defaults to `False`, fails loud at
  startup if neither auth nor the dev escape hatch is configured.
- **F-API-3** (zip-slip in `/upload-bundle`) — fixed: each archive
  member's resolved path is verified to live inside its target root;
  any `..` segment, absolute path, or escape attempt rejects the
  whole upload.
- **F-API-4** (path traversal in `/files/{root}/{folder}/{filename}`)
  — fixed via shared `_safe_resolve` helper that validates each
  component against an allowlist regex, then verifies the resolved
  path is contained in the root.
- **F-API-5** (no input validation on path components) — fixed by the
  same `_safe_resolve` helper. Allowed chars: `[A-Za-z0-9._-]`.
- **F-API-25** (insecure CORS origin string concatenation) — moot:
  origins are split from a comma-separated env var with proper
  trimming; no concatenation. `_DEFAULT_DEV_ORIGINS` only applies
  when `_ALLOW_UNAUTH` is true (i.e., dev mode).

### 2026-04-28 — ML: Silent feature imputation guard

`pooled_pipeline.prepare_pooled_features` now distinguishes required
vs optional missing features. Required features are columns NOT in
`OPTIONAL_FEATURE_COLS` (macro/HTF/futures are explicitly optional).
If ≥10% of required features are missing, training raises
`ValueError` instead of silent zero-imputation. Optional misses get
one concise log line.

### 2026-04-28 — Bot: backtest cache key included signal stream

`BacktestService.BuildRunKey` now appends a SHA-256 digest of the
signal stream (count + ticker/tf/direction/timestamp/confidence per
signal). Previously, two ML runs that pre-filtered signals
differently (different `min_confidence` floors, etc.) produced the
same `runKey`, causing the bot to serve a cached previous-floor run.

### 2026-04-28 — UI: Data Lab cleanup

Removed the dead `Test & Validate` and `Run` tabs from Data Lab,
along with all referenced state, methods, and SCSS. Removed the
orphaned `predictions/` feature folder. Removed the
`PipelineState`/`PhaseState`/`cancelRun`/`resetState` machinery from
`pipeline.service.ts` (only used by the deleted tabs).

### 2026-04-28 — ML: `run_pooled_pipeline` re-raises after error emit

The top-level `except` in `run_pooled_pipeline` previously emitted a
`phase: error` event and returned normally — fine for the SSE/UI
flow, but a silent failure for any non-streaming caller. Now
re-raises after the error emit. UI flow unchanged (the error event
still drains from the progress queue before the worker thread
terminates); scripted/background callers see the real exception.

### 2026-04-28 — UI: AppComponent test scaffolding cleanup

`app.component.spec.ts` had two leftover Karma tests from `ng new`
(`should have the 'KryptoLens' title`, `should render title`)
that referenced an `app.title` property and an `<h1>` element
that don't exist on the current shell-only `AppComponent`. Tests
removed; the smoke test (`should create the app`) is retained.

### 2026-04-28 — ML: Embargo respects per-dataset labeler params

`/data/batch-relabel` now writes a `labeler_meta.json` sidecar in
each dataset directory capturing `forward_bars`/`atr_mult_up`/
`atr_mult_down` actually used. `pooled_pipeline` reads this at
training time and sizes the embargo to match. Falls back to
`TF_SWING_DEFAULTS` for legacy datasets. Mixed values across tickers
emit a WARN and use the max (most conservative) horizon.
