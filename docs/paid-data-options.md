# Paid Data Sources for KryptoLens ML — Ranked by Expected Lift × Cost

Context: halal-only, long-only crypto trend prediction across 54 tickers,
TFs from 15m to 1d. Current feature set is OHLC + OI + funding + Fear & Greed
(schema v5 dropped CoinGecko-derived btc_dom and total_mcap columns).

---

## Tier 1 — highest expected lift

### 1. On-chain metrics — Glassnode or CryptoQuant

- **What**: exchange netflow, MVRV-Z, SOPR, realized cap, active addresses,
  supply-in-profit, miner flows, stablecoin supply ratio. These are the
  features with the most peer-reviewed alpha evidence in crypto (vs TA-only
  models). Especially strong on BTC/ETH and major L1s.
- **Why it matters**: current features are 100% market-microstructure
  (OHLC + OI + funding + F&G). On-chain captures *holder behavior* — a
  different signal axis. Trend-prediction models that combine the two
  consistently outperform either alone.
- **Cost**:
  - Glassnode Advanced: **$29/mo** (limited tier-2 metrics)
  - Glassnode Professional: **$799/mo** (full v1 API, all tier-3 metrics —
    the one researchers actually use)
  - CryptoQuant Advanced: **$29/mo**, Professional: **$99/mo**,
    Premium: **$799/mo**
- **Coverage caveat**: most metrics exist for ~20 of 54 tickers. Enriches
  majors; smallcaps stay TA-only.
- **Eng effort**: 2–3 days to integrate cleanly, plus warmup horizon (some
  metrics need 90+ days history per ticker).

### 2. Long-history OI + funding + liquidations — CoinGlass or Laevitas

- **What**: aggregated derivatives data across Binance/Bybit/OKX/Deribit
  with multi-year history. Binance public API only retains ~30 days of OI
  — that's the actual bottleneck on current futures features.
- **Why it matters**: current OI/funding columns have shallow history at
  sub-4h TFs. Aggregated cross-venue OI + long/short ratio + liquidation
  heatmaps are well-known leading indicators for short-term reversals —
  exactly the model's job.
- **Cost**:
  - CoinGlass API: **$29/mo (Hobbyist)** to **$299/mo (Standard)** to
    **$699/mo (Pro)** — historical depth scales with tier
  - Laevitas: **$99–$499/mo** depending on cadence
- **Eng effort**: ~1 day; same shape as existing futures fetch.

---

## Tier 2 — moderate lift, lower cost

### 3. CoinGecko Pro or CoinMarketCap Pro — restores what was dropped

- **What**: historical `btc_dom`, `eth_dom`, `total_mcap_usd`, stablecoin
  mcap, all the columns removed in schema v5. Plus categorized sector
  indices (DeFi index, AI index, etc).
- **Why it matters**: BTC dominance and total mcap have real macro-regime
  signal. They were dropped because the free tier was unusable, not
  because they were unhelpful.
- **Cost**:
  - CoinGecko Analyst: **$129/mo** (500k calls/mo, full historical)
  - CoinGecko Lite: **$129/mo** | Pro: **$499/mo**
  - CoinMarketCap Hobbyist: **$29/mo** (limited history) |
    Standard: **$99/mo** | Professional: **$333/mo**
- **Eng effort**: tiny — supplementary fetcher already exists; just unstub
  `fetch_coingecko_historical` and bump schema back.

### 4. Messari Pro — fundamentals + events

- **What**: tokenomics, unlock schedules, governance events, network
  revenue, validator/staker counts, project roadmap milestones.
- **Why it matters**: token unlocks are the single biggest known supply
  shock in crypto and they're scheduled — a perfect feature for
  predictable downside risk. Currently invisible to the model.
- **Cost**: **$30/mo Lite** | **$200/mo Pro** (API + screener)
- **Eng effort**: 1 day. Unlock-schedule features are easy: "days until
  next unlock", "size of next unlock as % circulating".

---

## Tier 3 — high cost, niche lift

### 5. Kaiko / Tardis.dev — order book + tick data

- **What**: full L2 order book snapshots, trade ticks, cross-venue
  execution data.
- **Why it matters**: only useful at sub-15m TFs or for microstructure
  features (book imbalance, trade flow toxicity). At current 15m–1d
  horizon this is overkill.
- **Cost**: **$500–$2000+/mo** typically; Tardis has historical data
  downloads from ~$100/mo for a single exchange.
- **Skip unless** pushing to <5m signals.

### 6. Sentiment — Santiment or LunarCrush

- **What**: social volume, dev activity (GitHub commits), weighted social
  sentiment, influencer scoring.
- **Why it matters**: mixed evidence in literature. Dev-activity has
  *some* signal for fundamentals; social sentiment is mostly noise except
  at extremes (which F&G already captures).
- **Cost**: Santiment **$49–$249/mo**; LunarCrush **$24–$240/mo**
- **Skip unless** specifically wanting a sentiment-divergence signal.

---

## Recommendation for the KryptoLens stack

If spending **~$250/mo total**:

| Source | Tier | Cost |
|---|---|---|
| CryptoQuant Professional | on-chain for BTC/ETH/majors | $99 |
| CoinGlass Hobbyist | long-history OI/funding | $29 |
| CoinGecko Analyst | restores btc_dom + total_mcap | $129 |
| **Total** | | **$257/mo** |

The CoinGlass + CoinGecko pieces are mechanical wins (engineering already
in place, just needs better data). The CryptoQuant piece is where the
real new alpha lives.

**Tight-budget start**: CoinGlass Hobbyist alone ($29) — directly fixes
sub-4h futures-data sparsity (a known pain point), and the integration
matches existing code.

---

## Honest caveats

- None of these will fix a fundamentally noise-bound 15m model. If the
  15m backtest looks like a coin flip after retraining, it's likely
  structural (microstructure noise > predictable trend at that horizon),
  and paid data won't change that.
- On-chain data needs ~90 days of warmup per ticker — initial retrain
  uses a smaller effective dataset.
- Schema bump (v5 → v6) every time a column family is added. Plan one
  combined bump rather than three separate ones.
