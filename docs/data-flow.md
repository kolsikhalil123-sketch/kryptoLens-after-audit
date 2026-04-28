# Data Flow

## End-to-end: raw data → executed trade

### 1. Data acquisition (UI-initiated, ML-executed)

User opens the **Data Lab** in the UI and picks a ticker, timeframe,
and date range. The UI calls:

- `GET ML /data/fetch` (or its historical/futures equivalents via
  the corresponding services) → ML fetches OHLCV + supplementary
  features (BTC dominance, fear/greed index, long/short ratios)
  from Binance via `binance_live.py`.
- Results stream back to the UI as the dataset is assembled.

### 2. Labeling (client-preview, then server-authoritative)

The UI can show a **labeling preview** in-browser via
`label-calc.service.ts` so the operator can tune parameters. When
it's time to actually save labels for training:

- `POST ML /data/save` → server-side labeling via
  `compute_swing_labels_v2` in `utils/swing_labeler.py`, persists
  CSVs with the full schema (including `forward_bars` trimmed per
  batch 5 fix).

### 3. Training (UI-initiated, ML-streamed)

- `POST ML /pipeline/run-pooled` → starts a pooled multi-ticker
  training run. Returns a `run_id`.
- UI opens an SSE stream against ML to watch progress: features
  prepared, folds running, CV results, SHAP computation, model
  bundle written to `models/<fingerprint>/`.
- On completion, the model bundle is available for inference. Its
  `fingerprint` is the identity used by the Bot to verify signals
  come from a known model.

### 4. Backtest (optional sanity check)

- `POST ML /backtest` with the model fingerprint and a date range.
  Runs `run_inference_on_dataframe` over historical data and
  reports metrics. UI visualizes trade-by-trade outcomes.

### 5. Live mode activation

- `POST ML /live/config` with:
  - `enabled: true`
  - `intervals: {1h: <model_fp>, 4h: <model_fp>, …}`
  - `bot_signal_url: "http://<bot-host>:5000/signal"`
  - `bot_webhook_secret: "<hex>"`
- `api.py` atomically writes `live_config.json` (temp + rename,
  batch 3 F-SCH-3).
- For each pinned TF, `api.py` spawns a `tf_scheduler.py`
  subprocess.

### 6. Signal emission (ML → Bot)

At each candle close for a pinned TF, the subprocess:

1. Fetches the closed candle + updated features.
2. Runs inference with the model pinned to that TF.
3. Applies conformal prediction — if the prediction set is
   ambiguous, `set_size = 2` (abstain); if confident, `set_size = 1`.
4. If confident and above `min_confidence`, **POSTs to the Bot**
   `/signal` with payload:

```json
{
  "Ticker":     "BTC",
  "Tf":         "1h",
  "Direction":  "buy",
  "Confidence": 0.61,
  "Accuracy":   0.68,
  "Price":      62431.50,
  "ModelFp":    "abc123…",
  "CandleTs":   1714000000,
  "SetSize":    1,
  "Secret":     "<shared_secret>"
}
```

The shared secret travels in the body. The Bot uses a timing-safe
compare. In a future hardening pass this should move to an
`X-Signature` header with HMAC — but that's an ECOSYSTEM change.

### 7. Signal validation (Bot)

`SignalController.ReceiveSignal` runs, in order:

1. **Server misconfig check** — if `Signal:SharedSecret` is empty
   in `appsettings.json`, returns HTTP 500 `server_misconfigured`
   and refuses all signals. Fail loud.
2. **Auth** — `CryptographicEquals(signal.Secret, expectedSecret)`.
   Timing-safe. Mismatch → 401.
3. **Basic validation** — ticker / direction / price / candle_ts
   non-empty and positive.
4. **Freshness** — `(now - candle_ts) > StaleSignalMaxSeconds`
   (default 14400 = 4h) → returns 200 with
   `{ status: "stale_signal" }`. Not a rejection HTTP code —
   returning 200 prevents the ML side from retrying.
5. **Future check** — `ageSeconds < -300` (5-minute clock-skew
   grace) → same treatment.
6. **Halal allowlist** — inherited implicitly (the ML layer would
   not emit for an unknown ticker; Bot trusts the authenticated
   payload).
7. **Config read** — `cfgSvc.GetAsync()` loads the current
   `bot_config` row. Reads are per-request; no cache.
8. **Kill switch** — if set in bot_config, early-exit with
   `{ status: "kill_switch" }`.
9. **Slot accounting** — if total open positions ≥ MaxSlots, or
   per-ticker open ≥ MaxPerTicker → `{ status: "slot_full" }`.
10. **Min-accuracy / min-confidence** — if signal is below
    thresholds in config → `{ status: "below_threshold" }`.
11. **Spread check** — fresh `KrakenClient` quote → if book spread
    as percentage > `SpreadLimitPct` (default 0.5%) →
    `{ status: "spread_too_wide" }`.
12. **Open trade** — call `TradeService.OpenTradeAsync(...)`
    passing ticker/tf/price so the service can compute ATR-scaled
    stop.

### 8. Execution (Bot)

`TradeService.OpenTradeAsync`:

1. Computes stop-loss price:
   - Mode = `fixed_pct`: `entry × (1 - StopLossPct/100)`
   - Mode = `atr_scaled`: `entry × (1 - StopLossAtrMult × ATR/entry)`,
     clamped to [StopLossMinPct, StopLossMaxPct]
2. Calculates slot size:
   - Mode = `fixed_init`: `InitialBalance × SlotPct`
   - Mode = `tracked_equity`:
     `(InitialBalance + realized_pnl_usd) × SlotPct`
3. Places a **market buy** via `KrakenClient`. Persists the
   `Trade` entity with entry, stop, slot size, signal reference,
   model fingerprint.
4. Records a `BotEvent` row for audit.
5. Fires Discord notification.

### 9. Post-execution lifecycle

- `StopLossWorker` polls positions and exits any that breach the
  stop price. Separate from any exchange-side stop order —
  belt-and-braces.
- `SignalEvaluationWorker` tracks each closed signal against its
  outcome to compute live accuracy.
- `ReconciliationWorker` compares local open positions to
  Kraken-reported open positions every 15 minutes. Any drift
  (phantom fill, missed cancellation) flips a block flag that
  refuses new trades until a human clears it.
- `EquitySnapshotWorker` writes an equity row every 15 minutes
  for drawdown math and compounding.

## Payload schemas

### ML → Bot signal payload

See `KryptoLens-Bot-main/TradingBot/Models/MlSignal.cs` for the
authoritative shape. Do not add fields on one side without adding
them on the other.

### Bot → Kraken order

See `KryptoLens-Bot-main/TradingBot/Services/KrakenClient.cs`. All
order-placing happens through one method; don't inline signed REST
calls elsewhere.

### UI → ML requests

See `KryptoLens-UI-main/src/app/core/services/pipeline.service.ts`
for the ML orchestration calls, and the other `*.service.ts` files
for narrower domains.

## Idempotency and retries

- **ML → Bot signals**: the ML side does **not** retry on HTTP
  error. One candle-close, one attempt. If the Bot was down, the
  signal is lost — that's a deliberate safety choice (don't trade
  on the next candle based on the previous one's intelligence).
- **Bot → Kraken**: `KrakenClient` has retry with backoff for
  transient errors. Order placement is not retried on ambiguous
  failure — the reconciliation worker is the safety net that
  catches "order may or may not have filled" cases.
- **UI → any**: retry is at the component level. Most actions are
  read-only or explicitly operator-triggered, so invisible retry
  would be wrong.
