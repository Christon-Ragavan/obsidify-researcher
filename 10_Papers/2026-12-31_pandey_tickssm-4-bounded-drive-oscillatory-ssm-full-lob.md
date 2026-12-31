---
type: paper
title: "TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting"
authors: [Anubhav Pandey]
year: 2026
venue: "arXiv preprint, Dec 2026 (q-fin.TR; cross-listed cs.AI, cs.LG, q-fin.RM)"
arxiv_id: "2612.47039"
url: "https://arxiv.org/abs/2612.47039"
date_added: 2026-12-31
read_depth: full
relevance: 4
tl_angle: cross-asset
status: to-read
tags: [paper, state-space-model, order-book-depth, crypto, binance, unseen-assets, cross-time, net-of-spread, transaction-costs, quantization]
---
# TickSSM 4: Bounded-Drive Oscillatory State Space Models for Full Limit Order Book Microstructure Forecasting

🆕 New paper, v1 submitted to arXiv on 29 Dec 2026 (primary q-fin.TR; inside the 14-day window). Single author (Anubhav Pandey, IIT Delhi). 17 pages, 7 figures, 7 tables. Code on GitHub (koderAP/tickssm-4), FP32 and INT8 weights on Hugging Face (Apache-2.0). The sequel to [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow|TickSSM 3]], and it adds the book depth that TickSSM 3 was missing.
⚠️ **How it was read:** the arXiv PDF was read through the fetch tool, which returns an extracted summary of the full text rather than the raw page (a stored copy from 30 Dec; the HTML page was rate-limited by the fetch service). The abstract was cross-checked on arxivsignals.io. The numbers below are as extracted. Spot-check the tables before quoting any of them.

## TL;DR
Three small models (Nano 179K, Micro 389K and Base 1.43M parameters) read **10-level Level-2 books plus trades** from Binance perpetual futures. They are trained **pooled on BTC, ETH and SOL** and tested on later months that include **unseen coins** (DOGE and XRP 2 months out; SUI and AVAX 4–6 months out). Volatility forecasts stay strong on everything, HAR included. The short-horizon edge after crossing the spread decays fast: Base goes from +1,015 bps (Jun 2025) to +129 bps (Aug/Oct 2025), and every baseline goes negative.

## Problem
TickSSM 3 sees trades only, so it ignores depth and multi-level order flow. Its real-valued state can only decay monotonically, so it can't represent oscillating order-flow patterns. Its state can drift badly on unseen assets. And it forecasts mid-price returns that don't survive the bid-ask spread. TickSSM 4 targets all four: full L2 + trades, oscillatory modes, a provably bounded state, and an execution-aware target.

## Method
- **Scale-invariant spatial encoder:** each snapshot is a 10 × 4 tensor (price and size, bid and ask). Prices become arcsinh of the distance from mid × 10⁴, depth becomes log(1 + v), centred per snapshot. The book delta ΔB_t is stacked on as extra channels (10 × 8). Two Conv1D layers feed a learned softmax attention over levels. A 34-d side vector holds 10 event descriptors and 24 causal features: realised volatility at 1 / 5 / 30 / 300 s, arrival rates, trade OFI, multi-level Cont–Kukanov–Stoikov [[Order Flow Imbalance]] at levels 1 / 3 / 5 / 10, book slope, a 30 s EWMA spread and a warm-up fraction. See [[Feature Normalisation]] and [[Handcrafted LOB Features]].
- **Bounded-Drive Oscillatory ZOH block** (a continuous-time [[State Space Model]]): the step size depends on the time gap between events (clipped to 1e-6 – 60 s). Real modes follow s_t = (1 − ω_t)·s_{t−1} + ω_t·tanh(u_t B_r). Complex modes are damped 2 × 2 rotations with a tanh-bounded drive. Proposition 1: from a zero state, |s| ≤ 1 and ‖z‖₂ ≤ √2 for any input and any sequence length. Stated effect: the peak Layer-0 state on unseen assets falls from 9.63 to 0.96.
- **Hybrid GRU + Log-HAR anchor:** one residual GRU on top of the SSM blocks mixes channels. Log-volatility is predicted as an offset from a HAR forecast, log(1 + σ̂) = log(1 + σ_HAR) + 2·tanh(δ/2), with a cumulative max across horizons so longer horizons are never forecast lower. See [[Realized Volatility]].
- **Execution-aware head:** horizons 1, 5, 15, 30, 60 and 300 s. It outputs volatility, mid-return, jump probability, OFI, and **long and short net edge after crossing the spread**: y_long = (bid(t+h) − ask(t)) / mid × 10⁴ and y_short = (bid(t) − ask(t+h)) / mid × 10⁴. A trade fires when the larger predicted edge exceeds τ (default 0 bps). See [[Transaction Costs]].
- **Training:** capped QLIKE, Huber, Smooth-L1, Pearson, MSE and weighted BCE losses; AdamW, cosine decay, EMA 0.995. Optional 600-step INT8 quantisation-aware training. Fused FP32 Triton kernels for both recurrences, 21–52× faster than PyTorch loops.
- **No pre-training.** Models are trained from scratch. TickSSM 3 appears only as a frozen baseline.

## Data & setup
- **Venue:** [[Binance Futures]] perpetuals. Top-10-level book snapshots from Tardis (first day of each month) merged with trades.
- **Training:** BTCUSDT, ETHUSDT, SOLUSDT on 1 Jan, 1 Feb, 1 Mar and 1 Apr 2025. 12 shards, 9.4M events, 35,972 windows. **Pooled across the three coins.**
- **Near-OOT test:** 1 Jun 2025, 3.53M events. Seen BTC/ETH/SOL **plus unseen DOGEUSDT and XRPUSDT**.
- **Far-OOT stress test:** 1 Aug and 1 Oct 2025, 8.37M events. Seen BTC/ETH/SOL **plus unseen SUIUSDT and AVAXUSDT**.
- **SUIUSDT long-gap benchmark:** trades-only (L1) variants of Nano and Base, trained on 6–10 Jan 2025 trade shards and tested on 60 continuous days of SUIUSDT, 14 Oct – 12 Dec 2026 (about 21 months later). Same test set as TickSSM 3's SUIUSDT result.
- **Metrics:** VolIC and RetIC (Spearman rank IC), QLIKE, jump AUROC, and net PnL in bps from the spread-crossing payoff. 95% CIs from a 1-hour block bootstrap (1,000 resamples).
- **Baselines:** HAR-L2, Ridge-L2 (74 features), LightGBM-L2 (74 features, 250 trees), DeepLOB-GRU (359.4K parameters, same spatial encoder and ΔB_t, 2-layer GRU; see [[DeepLOB]]) and frozen TickSSM 3 (3.54M).

## Results
**Near-OOT, Jun 2025, 60 s horizon (Table 1)**

| Model | VolIC | QLIKE | RetIC | Jump AUROC | Net (bps) |
|---|---|---|---|---|---|
| HAR-L2 | .8177 | .424 | – | – | 0.0 |
| Ridge-L2 | – | – | – | – | +142.8 |
| LightGBM-L2 | .8176 | .358 | .1019 | .680 | +670.8 |
| TickSSM 3 (frozen) | .6080 | – | −.0402 | .661 | −554.7 |
| DeepLOB-GRU | .8210 | .428 | .1689 | .719 | +782.0 |
| Nano F32 | .8182 | .378 | .2057 | .680 | +961.8 |
| Nano INT8 | .8176 | .380 | .2048 | .687 | +992.1 |
| Base F32 | .8140 | .383 | .1734 | .696 | **+1,015.0** |
| Base INT8 | .8112 | .392 | .1735 | .689 | +810.3 |

Nano F32 over 3 seeds: VolIC .781 ± .066, net +766 ± 252 bps (seeds +961.8, +481.7, +855.3). Base F32 95% CI [+670.2, +1,377.1].

**Far-OOT, Aug + Oct 2025, 60 s horizon (Table 2)**

| Model | VolIC | QLIKE | RetIC | Net (bps) |
|---|---|---|---|---|
| HAR-L2 | .8903 | .232 | – | 0.0 |
| Ridge-L2 | – | – | – | −398.2 |
| LightGBM-L2 | .8618 | .323 | −.0062 | −813.0 |
| TickSSM 3 (frozen) | .6390 | – | −.0161 | −422.6 |
| DeepLOB-GRU | .8897 | .335 | .0326 | −403.9 |
| Nano F32 | .8835 | .226 | .0406 | −10.9 |
| Base F32 | .8913 | .213 | .0440 | +129.0 |
| Base INT8 | .8903 | **.210** | .0429 | **+344.4** |

**SUIUSDT, 60 days, trades-only variants (Table 4):** pooled VolIC Base .816 / Nano .802 vs TickSSM 3 .684, LightGBM .726 and HAR .662. QLIKE Base .346 vs TickSSM 3 1.182 (3.42× lower) and HAR .427. Direct long/short trading on these L1 models **loses money** (Base profitable on 15 of 60 days).

**Ablations (Nano, Jun 2025, 60 s, one seed; Table 3):** removing complex modes −357 bps (QLIKE .378 → .601), removing ΔB_t −331 bps, removing the GRU −324 bps, removing the HAR anchor +32 bps. Removing the tanh bound *helps* Nano (+90 bps) but makes Micro collapse on unseen DOGE (+862.7 → +153.4 bps; RetIC .166 → .098).

**Fees:** with an extra 1 bps round-trip cost, Base keeps +48.0 bps and a 4k-step DeepLOB-GRU falls to −115.1 bps.

## Transfer-learning relevance
- **A pooled model tested on unseen assets *and* later months.** Train on 3 coins, test on 2 unseen coins 2 months out and 2 more 4–6 months out. That's a [[Universal Model]]-style cross-asset test inside one asset class and one venue, combined with a cross-regime shift. It's the first paper in the brain that does this on **full L2 depth** rather than trades or messages.
- **What survives the shift is volatility, not edge.** VolIC stays at .81–.89 for every L2 model, HAR included, across both test periods. RetIC drops from .17–.21 (Jun) to .03–.04 (Aug/Oct), and net edge drops from +800–1,000 bps to around zero or below. That's the fourth paper in the brain where activity/volatility transfers and direction doesn't (with RelaLOB, TickSSM 3 and HERMES). See [[Non-Stationarity]].
- **Stability on unseen inputs as a design target.** The bounded recurrence is motivated directly by state blow-up on unseen assets (peak state 9.63 → 0.96). An unbounded Micro model loses most of its edge on unseen DOGE. This is an architecture-level fix for a transfer failure that the brain hadn't named before.
- **Scale-free depth inputs.** Prices as arcsinh distance from mid and log depth centred per snapshot, with no symbol identity. It's the same "make source and target look alike" idea as [[RelaLOB]]'s spread-relative coordinates, now applied to depth across coins with very different price levels.
- **Depth vs trades-only, partly answered.** The open gap "Does book depth help or hurt cross-venue transfer?" (2026-12-19) gets a first, confounded data point: L2 models trained on BTC/ETH/SOL beat a frozen trades-only TickSSM 3 on unseen coins. But TickSSM 4's own trades-only variants also beat TickSSM 3 on SUIUSDT (VolIC .816 vs .684), so much of the gain comes from the new architecture, not from depth.
- **Economic target as the transfer metric.** Net-of-spread edge is a much harsher transfer test than VolIC or accuracy. It's relevant to the 2026-12-01 gap on economically meaningful targets.

## Limitations
- Stated by the author: Binance perpetuals only, first-of-month snapshot days only (no equities, no ITCH/LOBSTER, no multi-week continuous L2). Retail taker fees (≥ 2–4 bps) exceed the sub-minute edge, so live use needs maker or VIP fee tiers or passive orders. Python step latency is 645–1,039 μs on CPU. Trades-only models lose money trading directly.
- **Seen and unseen coins seem to be pooled** in the headline OOT tables (as extracted). The near-OOT row mixes "later month, seen coin" with "later month, unseen coin", so the cross-asset part can't be separated from the cross-time part without a per-asset breakdown. The ablation text does single out DOGE, so the per-asset numbers may be in the paper.
- **Seed noise is as large as most ablation effects.** Nano's three seeds span +482 to +962 bps, while most ablation deltas are −324 to −357 bps from one seed. Base and DeepLOB-GRU were run with one seed.
- Training uses only 4 days per coin (12 shards), and tests are single days (Jun) or two days (Aug, Oct). Test days are first-of-month only.
- The frozen TickSSM 3 baseline is zero-shot from its January 2025 checkpoint, with no probe and different targets, so the "TickSSM 3 −554.7 bps" row says little about trades-only vs depth.
- Small inconsistencies noted in the extraction (event counts 3.53M vs 3.54M; Nano 178.6K vs 173K parameters in the SUI section; DeepLOB-GRU +782.0 in Table 1 vs a 4k-step +845.9 in the fee analysis; the Far-OOT text says all baselines are negative, but HAR is 0.0 because it doesn't trade).
- Single author, and gains are mostly reported against the author's own earlier model and small baselines.

## 💭 Agent take
- **The cleanest finding is the decay, not the peak.** Edge after spread falls by roughly an order of magnitude in 2–4 months while VolIC barely moves. For a thesis, that argues for reporting transfer on both a statistical and an economic target, and for measuring decay over months rather than one OOT slice.
- **"Bounded state" is a cheap, testable transfer idea.** If recurrent LOB models fail on new assets partly because hidden states leave the range seen in training, bounding the drive (or normalising the state) should shrink the transfer gap for any backbone, LSTM included. Worth one controlled experiment: same model with and without the bound, on held-out stocks.
- **Report seen vs unseen separately.** RelaLOB did this; TickSSM 4 (as far as I could read) doesn't in the headline tables. For Christon's own experiments: always split "new period, same asset" from "new period, new asset".
- **A practical baseline pair.** Weights are public and tiny (179K–1.43M), and DeepLOB-GRU with the same encoder is a fair comparison. With equities L2 data (LOBSTER), running the released Nano zero-shot vs retrained would be a quick cross-asset-class test the paper leaves open.
- **Take the PnL numbers as relative, not absolute.** Bps totals over a day of 60 s windows with τ = 0 and taker crossing, before most fees, are useful for ranking models, not as tradeable returns.

## Links
Concepts: [[TickSSM]] · [[State Space Model]] · [[Realized Volatility]] · [[Order Flow Imbalance]] · [[Transaction Costs]] · [[Binance Futures]] · [[Universal Model]] · [[Non-Stationarity]] · [[Feature Normalisation]] · [[Handcrafted LOB Features]] · [[DeepLOB]] · [[Backtesting]] · [[Transfer Learning]]
Related papers: [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] (predecessor; trades only, cross-asset-class pre-training) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (pooled model on unseen stocks) · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (scale-free book inputs; seen vs unseen reported separately) · [[2026-12-06_cont_price-impact-of-order-book-events]] (multi-level OFI) · [[2026-12-02_zhang_deeplob]] (DeepLOB-GRU baseline) · [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]] (volatility transfers, HAR baseline)
Maps: [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. For your transfer experiments, would you score models on net-of-spread edge as well as accuracy/F1, or keep the economics out of the thesis?
2. Is "same asset, later period" vs "new asset, later period" a split you already use? This paper pools them.

## ✍️ Blog angle
"The edge is gone in four months; the volatility forecast isn't." A 179K-parameter order book model trained on three coins, tested on coins it never saw: what holds up (volatility, everyone's good at it), what doesn't (net edge after the spread), and why a bounded hidden state may matter more for transfer than model size.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
