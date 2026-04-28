# KryptoLens — Feature Inventory and Data Sources

Snapshot as of 2026-04-25 (schema versions: features=v5, indicators=v4, labels=v3).
Halal-only, long-only, 54 tickers.

This document lists every column the model can see, where it comes from, and
how it's computed. "UI" = computed in browser; "ML" = computed in Python
backend; "Source" = external API.

---

## 0. Base OHLCV + metadata

These start every CSV row. **Source: Binance public REST** (`/api/v3/klines`).
Fetched in the UI by `binance.service.ts`; in the Bot for backtest by
`BinanceOhlcClient`. Kraken is **only** used for live order execution — never
for training or backtest data.

| Column | Description |
|---|---|
| `timestamp` | unix seconds, candle open |
| `datetime` | ISO 8601 |
| `open`, `high`, `low`, `close` | Binance spot |
| `volume` | base-asset volume |
| `buy_volume` | taker buy volume |
| `num_trades` | trade count |

---

## 1. Local technical indicators

**Computed in UI** by `indicator-calc.service.ts` from the OHLCV above.
Defined in `feature-columns.constant.ts → LOCAL_INDICATOR_COLUMNS`.
Mirrored on the ML side in `utils/features.py → INDICATOR_COLS`.

### Trend
- `ma50`, `ma200` — simple moving averages
- `kama` — Kaufman adaptive MA
- `avwap` — anchored VWAP
- `donchian_upper`, `donchian_mid`, `donchian_lower`
- `adx`, `diPlus`, `diMinus` — directional indicators

### Momentum
- `rsi14`, `rsi2`, `roc10`
- `macd`, `macd_signal`, `macd_histogram`

### Reversal / exhaustion
- `bb_upper`, `bb_middle`, `bb_lower`, `bb_width`
- `zscore`
- `keltner_upper`, `keltner_mid`, `keltner_lower`

### Volume / order flow
- `obv` — on-balance volume
- `cvd` — cumulative volume delta

### Volatility & regime
- `atr14`, `atr_pct`, `hv20` (20-period historical vol)

### Phase-1 derived (UI side, from OHLCV + indicators above)
- `linreg_slope_20`, `linreg_slope_5`
- `macd_hist_slope`, `rsi_14_direction`
- `bb_position`, `close_vs_ema20`, `high_low_rank_50`
- `obv_slope_norm`, `vol_trend_ratio`, `vol_pct_rank`
- `hurst_exp_50`, `bb_width_pct_rank`

> Many of these are **leaky for EMA labels** and excluded by
> `EMA_LEAKY_COLS` in `features.py`. They are clean for forward-return /
> triple-barrier labels.

---

## 2. Derived ratio features

**Computed in ML** by `features.py → add_derived_features` from the
indicators above. Regime-agnostic ratios; no extra fetch.

- `close_vs_bb_mid`, `bb_position`, `keltner_position`
- `close_vs_donch_mid`, `di_diff`
- `volume_ratio`, `volume_surge`
- `body_ratio`, `upper_wick`, `lower_wick`, `candle_direction`
- `trade_size`, `trade_intensity`
- `funding_rate_z`, `oi_change_pct`, `oi_volume_ratio`,
  `ls_ratio_z`, `fut_flow_ratio`

---

## 3. Delta features (change-over-N-bars)

**Computed in ML** by `features.py → add_delta_features`. Windows: 3 and 10
bars. Auto-named as `<base>_d3`, `<base>_d10`.

Base columns: `rsi14`, `roc10`, `adx`, `di_diff`, `macd_histogram`,
`bb_width`, `atr_pct`, `close_vs_avwap`, `close_vs_ma50`, `bb_position`,
`volume_ratio`, `cvd`, `volume_surge`, `trade_intensity`, `trade_size`,
`funding_rate_z`, `oi_change_pct`, `ls_ratio_z`, `hv20`.

---

## 4. Futures positioning

**Source: Binance Futures public API (fapi)**, no auth. Fetched in UI by
`futures-fetch.service.ts`. Defined in `FUTURES_COLUMNS`.

| Column | Endpoint | Cadence |
|---|---|---|
| `funding_rate` | `/fapi/v1/fundingRate` | every 8h, forward-filled |
| `open_interest`, `oi_value` | `/futures/data/openInterestHist` | candle interval |
| `ls_ratio`, `fut_buy_vol`, `fut_sell_vol` | `/futures/data/takerlongshortRatio` | candle interval |
| `global_ls_ratio` | `/futures/data/globalLongShortAccountRatio` | candle interval |
| `top_account_ls_ratio` | `/futures/data/topLongShortAccountRatio` | candle interval |
| `top_position_ls_ratio` | `/futures/data/topLongShortPositionRatio` | candle interval |

> **Known limitation**: Binance fapi retains only ~30 days of OI/LS history.
> Older candles get NaN here. Sub-4h TFs were sparse on F&G coverage until
> the 24h tolerance floor was added (F-UI-010).

### Derived positioning (UI, in `data-lab.component.ts`)
- `ls_ratio_delta` — change in `ls_ratio`
- `top_acct_vs_global` — `top_account_ls_ratio - global_ls_ratio`
- `fg_delta_3` — 3-day F&G delta
- `fg_regime` — categorical {fear, neutral, greed} (CatBoost-native)

---

## 5. Sentiment

| Column | Source | Cadence |
|---|---|---|
| `fear_greed` | **Alternative.me** `/fng/` (free, no key) | daily |

Fetched in `futures-fetch.service.ts → fetchFearGreed`.

---

## 6. Macro

**Source: FRED API** (Federal Reserve Economic Data, free key).
Fetched server-side in `utils/supplementary.py`. Daily-native; deltas/slopes
computed on the daily series, then forward-filled to candle timestamps.

| Column | FRED series | Description |
|---|---|---|
| `dxy_close` | `DTWEXBGS` | Trade-weighted USD index |
| `dxy_slope_20` | derived | 20-day linreg slope of DXY |
| `us10y_rate` | `DGS10` | 10-year treasury yield |
| `us10y_delta_20d` | derived | 20-day delta of yield |

> **Dropped in schema v5** (2026-04-25): `btc_dom`, `btc_dom_delta_24h`,
> `total_mcap_usd`, `total_mcap_delta_3d`. CoinGecko Demo gates the
> `/global/market_cap_chart` endpoint behind Pro, and all free alternatives
> (CoinPaprika free, CoinCap v2, Messari free) are 365-day-rolling or
> sunset. `fetch_coingecko_historical` is now a no-op stub returning empty
> dicts. Restoring requires a paid CoinGecko/CoinMarketCap subscription —
> see `docs/paid-data-options.md`.

---

## 7. HTF alignment (1h candles only)

**Computed in ML** by the labeler when `iv === '1h'`. Forward-filled from
the 4h timeframe onto 1h. Defined in `HTF_COLUMNS`. Empty strings on
non-1h timeframes by design.

- `htf_trend_align` — categorical: up/down/flat on the 4h leg
- `htf_leg_slope` — slope of the 4h trend leg
- `htf_dist_from_pivot` — distance from last 4h pivot
- `htf_leg_conf` — confidence score of the 4h leg

---

## 8. Labeler leg structure

**Computed in ML** by `swing_labeler.py` during labeling. Defined in
`LABELER_LEG_COLUMNS`. Available across all timeframes.

- `leg_confidence_score` — confidence of the active swing leg
- `leg_slope_norm` — normalized slope of the active leg
- `dist_from_pivot` — bars / price-distance since last pivot
- `pivot_type_last` — categorical {high, low}

> `leg_confidence_score` is **leaky for EMA labels** (it IS the EMA label
> confidence) and excluded in that mode.

---

## 9. Labels (target)

**Computed in ML**. One of three modes per request.

| Mode | File | Default? | Notes |
|---|---|---|---|
| `triple_barrier` | `labels_triple.csv` | yes (ML labeler) | TP/SL barriers, ATR-scaled |
| `forward_return` | `labels_forward.csv` | yes (UI fetch) | N-bar forward return + threshold |
| `ema_alignment` | `labels_ema.csv` | legacy | Leaky against EMA-derived features |

Label columns: `label`, `label_confidence`, `max_forward_return`,
`max_forward_drawdown`, `forward_bars`, `label_mode`.

Binary class map: `{Downtrend: 0, Uptrend: 1}` (3-class legacy:
`{Downtrend: -1, Sideways: 0, Uptrend: 1}`).

---

## Summary by data source

| Source | Auth | Cost | Used for |
|---|---|---|---|
| **Binance spot** (`api.binance.com`) | none | free | OHLCV, training data, backtest data |
| **Binance Futures** (`fapi.binance.com`) | none | free | funding, OI, LS ratios, top-trader ratios |
| **Alternative.me** | none | free | Fear & Greed index |
| **FRED** | free key | free | DXY, US10Y |
| **Kraken** | API key | free tier | live order execution **only** |
| ~~CoinGecko free~~ | demo key | free | **dropped** in schema v5 |

---

## What this inventory excludes (intentionally)

- **Schema metadata columns** (`is_tail`, schema header comments) — not
  features, just file format.
- **Tickers** — see `KryptoLens-UI/src/app/core/constants/tickers.constant.ts`
  (must match ML's halal allowlist).
- **Bot-side signals/trades schema** — see `KryptoLens-Bot/TradingBot/Data/Entities.cs`.
  These are downstream of the ML model, not features into it.
