---
type: paper
title: "TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans"
authors: [Anubhav Pandey]
year: 2026
venue: "arXiv preprint, Dec 2026 (q-fin.ST; cross-listed cs.LG, q-fin.RM)"
arxiv_id: "2612.26164"
url: "https://arxiv.org/abs/2612.26164"
date_added: 2026-12-19
read_depth: full
relevance: 4
tl_angle: pretraining
status: to-read
tags: [paper, foundation-model, self-supervised, state-space-model, order-flow, realized-volatility, zero-shot, cross-asset-class, crypto, polymarket]
---
# TickSSM 3: Nested Multi-Horizon Order-Flow Forecasting with Fused Continuous-Time Scans

🆕 New paper, v1 submitted to arXiv on 16 Dec 2026 and listed 17 Dec (primary q-fin.ST; inside the 14-day window). Single author (Anubhav Pandey, IIT Delhi). 15 pages, 6 figures, code and weights released under MIT.
⚠️ **How it was read:** the full arXiv HTML was read in three passes through the fetch tool, which returns an extracted summary rather than the raw page (the PDF was rate-limited). The numbers below are as extracted; spot-check the tables before quoting any of them.

## TL;DR
A small (3.54M-parameter) continuous-time state-space model is **pre-trained self-supervised on trade streams from four asset classes** (crypto futures, Nasdaq equities, spot FX, spot gold). One "nested" head then forecasts volatility, trade count, return, order-flow imbalance and jump probability from 5 s to 15 min. It is tested **zero-shot** on held-out BTC/ETH days, on five venues (including Polymarket, which it never saw) and on an unseen coin (SUIUSDT, 60 days). Volatility and activity transfer well; return direction barely does.

## Problem
Earlier TickSSM versions (v1, v2) give an O(1)-per-tick representation of raw trade streams, but using them needs a separate linear probe for every horizon and every venue. Independent probes can contradict each other across horizons (e.g. 60 s volatility above 5 min volatility), must be refitted per venue, and can't recalibrate online. Fixed-clock time-series foundation models resample trades onto bars and lose the asynchronous timing. The paper wants one streaming model that is consistent across horizons and usable on a new venue without refitting.

## Method
- **Backbone:** 6 selective state-space blocks (Mamba-style; see [[State Space Model]]), d_model 216, d_state 16, d_conv 4, expansion 2. 3.54M parameters, a constant 192 KB streaming state.
- **Continuous time:** the step size of the state update depends on the time gap between trades (Δt enters the discretisation through a softplus gate, with an exact zero-order-hold update), so irregular tick timing is modelled directly instead of resampled.
- **Inputs (16 per trade, all causal):** log time gap, trade side, log size and a z-scored log size, arcsinh price change and return, return scaled by 300 s volatility, rolling [[Realized Volatility]] (5 / 30 / 300 s), rolling arrival intensity (5 / 30 / 300 s) and rolling signed [[Order Flow Imbalance]] (5 / 30 / 300 s). **Trades only (L1 executions): no quotes or book depth.**
- **Pre-training objectives ([[Self-Supervised Learning]]):** a log-normal-mixture marked temporal point process (next trade time and marks), a shock-conditioned "Market-JEPA" that predicts future latent states, a clock-time summary loss, VICReg regularisation against collapse, and a masked decision loss for the head.
- **Nested decision head:** horizons 5 / 15 / 30 / 60 / 300 / 900 s. Volatility and trade count are built as positive partial sums across horizons, so the longer-horizon forecast can never be smaller (the paper proves monotonicity, Proposition 3.2). Return and OFI are aggregated across bins; jump probability is a sigmoid per horizon.
- **Session RunAdapter:** backbone and head stay **frozen**. During a live session the adapter keeps a log-scale for volatility and count, an affine correction for return and OFI, and a logit bias for jumps. It updates only once the forecast horizon has elapsed (no look-ahead), with a capped step size (α ≤ 0.08, τ = 120 s); signed channels flip sign only after sustained negative correlation (threshold −0.25).
- **couple_position:** sizes an external trading signal by forecast volatility or a jump/disagreement gate, without ever reversing its sign.
- **Engineering:** a fused Triton scan kernel, 34.21× faster than the reference (403.30 → 11.79 ms on an A40). Pre-training run: 8,000 steps in 3.22 h on one A40.

## Data & setup
- **Pre-training corpus:** 63 "strictly disjoint" shards: 40 crypto futures, 3 Nasdaq equity days, 10 days of spot FX, 10 days of spot gold, balanced by inverse square root of shard size. **Shard dates aren't stated** in what I read. (The v1 model card lists Binance USD-M perpetuals for 8 coins, 6–10 Jan 2025; v3's mix is larger.)
- **Strict 5-day-gap BTC/ETH test (Table 1):** baselines (Linear on 20 features, LightGBM on 20 engineered features, v2 probe) and the TickSSM 3 probe are fitted on BTCUSDT and ETHUSDT, 8–10 Jan 2025. Test: BTCUSDT 16, 17, 18 and 20 Jan and ETHUSDT 16 Jan 2025. Queries every 15 s; non-overlapping samples n = 17,861 (15 s), 6,160 (60 s), 1,373 (300 s), 470 (900 s). Permutation controls bring correlations to zero. The TickSSM 3 *zero-shot* row uses the pre-trained head with no fitting on the train days.
- **Five-venue transfer (Table 2):** spot crypto (BTC/ETH), spot FX (EURUSDT), spot gold (PAXGUSDT), unseen 2012 Nasdaq equities (AAPL, MSFT, SPY; public [[LOBSTER]] samples) and live Polymarket CLOBs (no pre-training shards). Metric: 60 s realised-volatility RankIC.
- **Futures probe (Table 3):** 24 futures shards, 40.97M events; baselines HAR, LightGBM, an EventTransformer (3.24M), TickSSM v1 and v2.
- **SUIUSDT, 60 days (14 Oct – 12 Dec 2026):** USD-M futures trade tapes, 15M events, stated as disjoint from all pre-training data. Baselines (EWMA, HAR, LightGBM-20, EventTransformer, v2) are **refitted daily** on day d−1; TickSSM 3 zero-shot is never refitted. Trading results are gross mid-to-mid markouts **before maker/taker fees**.
- **Targets:** realised volatility, trade count, return, OFI and jump probability at 5 s – 15 min. Not mid-price direction classes.

## Results
**Strict BTC/ETH test, zero-shot head (correlations unless stated):**
- OFI: first at all four reported horizons (+0.222, +0.180, +0.185, +0.113).
- Return: first at 15 s and 60 s, but small (+0.070, +0.059).
- Trade count: first at 5 min and 15 min (+0.881, +0.850). Jump AUROC at 15 min: 0.738 (first).
- 15 min volatility: ties LightGBM (+0.621). With the RunAdapter, 15 s and 60 s volatility rise to +0.742 and +0.738.
- Under the same train-day probe protocol as the baselines, the frozen TickSSM 3 state beats v2 on 19 of 20 targets and is first overall on 13 of 20 (e.g. 15 s volatility +0.756, 15 s jump AUROC 0.838, 5 min return +0.073). LightGBM still leads 15 s – 5 min volatility in the strict protocol.

**Five-venue transfer, 60 s volatility RankIC** (HAR / LightGBM / v2 zero-shot / TickSSM 3 zero-shot / TickSSM 3 probe):

| Venue | HAR | LightGBM | v2 0-shot | v3 0-shot | v3 probe |
|---|---|---|---|---|---|
| Spot crypto | +0.471 | +0.441 | +0.266 | +0.358 | **+0.480** |
| Spot FX | +0.717 | **+0.794** | +0.439 | +0.585 | +0.747 |
| Spot gold | +0.593 | **+0.635** | +0.524 | +0.531 | +0.594 |
| Nasdaq 2012 (unseen) | **+0.395** | +0.282 | +0.096 | +0.168 | +0.234 |
| Polymarket (never seen) | +0.276 | +0.350 | +0.379 | **+0.418** | +0.224 |

Zero-shot v3 beats zero-shot v2 on all five venues but is the best method only on Polymarket.

**Futures probe:** 30 s tail-jump AUROC 0.768 and 5 s OFI +0.254 (best in the table). v2 is better on 60 s volatility (+0.672 vs +0.628) and LightGBM on 5 s count (+0.723 vs +0.677).

**SUIUSDT, 60 days zero-shot:** 60 s volatility RankIC +0.809; beats daily-refitted v2 on 46/60 days (p = 3.2e-6), LightGBM on 38/60 (p = 5.2e-3) and EventTransformer on 60/60. QLIKE 1.182 (5.40× lower than LightGBM, 37.8% lower than v2).

**Trading (all gross, before fees):** on held-out BTC/ETH sessions, 60 s OFI gating gives +352.7 to +1,126.2 bps; 300 s adverse-regime losses are cut by 70.6–87.3%. On SUIUSDT the paper reports an Avellaneda-Stoikov market maker at +172.83% return, Sharpe +41.12, 60/60 profitable days.

## Transfer-learning relevance
- **The first cross-asset-class pre-training result in the brain.** Pre-train once on crypto, equities, FX and gold; apply unchanged to an unseen coin and to a venue type with no pre-training data at all (Polymarket). This is the "Cross-asset-class (equities ↔ futures ↔ crypto)" row of [[Transfer Learning MOC]], which had no paper until now. See [[Pre-training and Fine-tuning]] and [[Universal Model]].
- **Zero-shot vs frozen probe vs target-fitted baselines, side by side.** Table 2 is close to the reporting layout a transfer chapter needs. It shows the honest picture: zero-shot wins only where the target has no history to fit (Polymarket). Where target data exist, a cheap probe on the frozen state or a LightGBM/HAR fitted on the venue is as good or better. That's evidence for "pre-train + light adaptation", not for zero-shot alone.
- **Adapting the head, not the features.** The RunAdapter is test-time adaptation with a frozen backbone: it only rescales and shifts outputs once realised targets arrive. It's the cheapest point on the [[Parameter-Efficient Fine-tuning]] spectrum and an online answer to [[Non-Stationarity]].
- **Scale-free inputs again.** Every input is a log, arcsinh, z-score or volatility-scaled quantity, with no symbol identifiers (per the v1 card). Same idea as [[RelaLOB]]'s spread-relative coordinates: make source and target inputs look alike before training. See [[Feature Normalisation]].
- **What transfers is activity, not direction.** Zero-shot volatility and trade-count scores are high (0.36–0.88) while return correlations stay at 0.06–0.07. This matches RelaLOB's "whether the price moves, not which way" result and the [[Research Gaps]] activity-vs-direction row.
- **OFI as a forecast target.** The head predicts future [[Order Flow Imbalance]] and does best there among the signed targets. Directly relevant to the gap "Is next-interval OFI a better pre-training target than mid-price direction?" (2026-12-06).

## Limitations
- Stated by the author: LightGBM on 20 engineered features still leads on 15 s – 5 min volatility in the strict protocol and on FX and gold; HAR leads on 2012 Nasdaq (only three public LOBSTER equity days); **trades only, no L2/L3 depth** (depth channels planned for "TickSSM 4"); **a single random seed**.
- Pre-training shard dates aren't stated, so I can't check that the January 2025 BTC/ETH test sessions are outside the pre-training data (SUIUSDT is stated to be disjoint).
- All PnL is gross mid-to-mid before fees; a Sharpe of 41 and 60/60 winning days are not plausible as net, tradeable numbers.
- Single author; "all-time highs" are relative to the author's own earlier versions; baselines are small (LightGBM-20, HAR, a 3.24M EventTransformer). No comparison with other order-flow foundation models in the tables I read (the v2 card mentions Kronos and Chronos-Bolt).
- Targets are volatility, count, OFI and jumps; no mid-price direction classes, so not directly comparable with [[DeepLOB]]-style results.

## 💭 Agent take
- **Treat it as a strong baseline to download, not a settled result.** The weights are public, tiny (3.5M) and run O(1) per tick. Zero-shot vs frozen-probe vs fine-tuned TickSSM 3 on your own data would be a cheap first "foundation model" row in a thesis table.
- **The useful finding is the venue pattern in Table 2.** Zero-shot pays off where the target has no history (Polymarket) and loses to venue-fitted LightGBM/HAR where history exists. If that holds generally, the value of LOB pre-training is largest for new or illiquid assets, which is a crisp thesis hypothesis.
- **Volatility transfers easily; direction doesn't.** That's now the third paper in the brain pointing the same way (with [[2026-12-16_zhang_relative-order-book-mid-price-forecasting|RelaLOB]] and, outside the brain, Shabashev's order-flow foundation model in the reading-queue suggestions, which reports zero-shot direction about 40% weaker than on its source asset). Transfer results on direction should be reported separately from activity or volatility results.
- **Trades-only is both a strength and a gap.** With no depth, the model sidesteps tick size and queue-structure differences between venues, which may be *why* it transfers across asset classes. Adding depth could help in-domain and hurt transfer. That's worth testing directly.
- **Check before trusting:** pre-training dates vs the BTC/ETH test days, whether LightGBM in Table 2 is fitted per venue, the Table 1 horizon labels for the OFI sweep, and seed variance.

## Links
Concepts: [[TickSSM]] · [[State Space Model]] · [[Realized Volatility]] · [[Pre-training and Fine-tuning]] · [[Self-Supervised Learning]] · [[Universal Model]] · [[Transfer Learning]] · [[Order Flow Imbalance]] · [[Parameter-Efficient Fine-tuning]] · [[Non-Stationarity]] · [[Feature Normalisation]] · [[Handcrafted LOB Features]] · [[LOBSTER]] · [[Backtesting]]
Related papers: [[2026-12-01_sirignano_universal-features-of-price-formation]] (pooled model across ~500 stocks; this extends pooling across asset classes) · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (scale-free inputs; activity transfers, direction doesn't) · [[2026-12-06_cont_price-impact-of-order-book-events]] (OFI) · [[2026-12-05_wallbridge_transformers-for-limit-order-books]] (the call for self-supervised pre-training) · [[2026-12-15_sun_passive-action-residual-flow-matching]] (frozen backbone + small adapter)
Maps: [[Transfer Learning MOC]] · [[LOB Prediction MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Does your thesis backbone need to see order book depth, or would a trades-only model like this count as a "LOB" baseline for you?
2. Would you run the released TickSSM 3 weights on your own data (zero-shot vs frozen probe vs fine-tune) as the first pretrained baseline?

## ✍️ Blog angle
"A 3.5M-parameter model that has never seen Polymarket beats LightGBM and HAR at forecasting its volatility." What a tiny pre-trained order-flow model gets right across crypto, FX, gold and equities, where it still loses to LightGBM, and why volatility transfers while direction doesn't.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
