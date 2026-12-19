---
type: paper
title: "Probabilistic mid-price forecasting with relative order book representations"
authors: [Peiguang Zhang, Heping Fang, Peng Yang]
year: 2026
venue: "arXiv preprint, Dec 2026 (q-fin.TR)"
arxiv_id: "2612.21695"
url: "https://arxiv.org/abs/2612.21695"
date_added: 2026-12-16
read_depth: abstract
relevance: 4
tl_angle: cross-asset
status: to-read
tags: [paper, mid-price, probabilistic-forecasting, calibration, normalisation, cross-asset, sse, lobster]
---
# Probabilistic mid-price forecasting with relative order book representations

🆕 New paper, v1 submitted to arXiv on 14 Dec 2026 (primary category q-fin.TR; inside the 14-day window).
⚠️ **Secondary sources only for the numbers.** On 16 Dec arxiv.org was rate-limited by the fetch service, so this note was built from two third-party summaries: an "evidence card" on thequant.space that extracts the paper's tables (it says its scores are LLM-assisted, not a replication), and a short news write-up on Finexus. **Every number below should be checked against the PDF** before it's quoted anywhere.
✅ **Checked on 17 Dec against the arXiv abstract page:** title, authors (Peiguang Zhang, Heping Fang, Peng Yang), v1 date (14 Dec 2026) and category. The abstract matches the gist of this note: RelaLOB mainly improves calibration of *movement activity* rather than direction across six Shanghai stock panels; depth shares stay informative on static quotes; branch gains are larger for training stocks and quieter sessions; on Nasdaq, simpler linear logit models do better on static one-tick books and RelaLOB only calibrates activity in wider-spread regimes. The PDF was still rate-limited, so the tables are not yet verified.
✅ **Checked on 19 Dec against the PDF (tables only):** the main-results numbers below match Table 3 (2023) and Table 5 (Q4 2024), which report **5-seed means**; the z-score ablation matches Table 4 (ΔNLL −0.0176 / −0.0352, ΔF1 +1.23 / +2.99); the SafeBiN comparison (Section 6.4, Fig. 6A) gives ΔNLL −0.0106 [−0.0146, −0.0071] on out-of-sample dates and −0.0154 [−0.0225, −0.0104] on non-training stocks. Best-baseline macro-F1 (not in the earlier summary): BinCTABL 0.5242 / 0.4683 (2023), DeepLOB (ϵ=1) 0.5259 and BinCTABL 0.4405 (Q4 2024). ⚠️ Section 6.5 quotes the Q4 2024 non-training comparison as "0.9677 vs 0.9739", which doesn't match Table 5 (0.9540 vs 0.9614); the paper doesn't explain why, so treat the table as primary. Nasdaq figures and the rest of the text not re-checked.

## TL;DR
RelaLOB is a probabilistic (Down / Stationary / Up) mid-price forecaster that feeds the model **relative coordinates**: each price level as a distance from the mid in units of the spread, so the input doesn't change if a stock's prices or volumes are rescaled. With window attention and a bid-ask branch it gets the best NLL on Shanghai stocks, and its edge over z-scored inputs is **about twice as large on stocks it never trained on**. Most of the gain is in predicting *whether* the price moves, not *which way*.

## Problem
Calibrated probabilities for mid-price moves are hard to get across stocks, because price scales, depth and how often the quote stays still differ a lot. The paper (as summarised) argues that the usual workflows either "leak unit mismatch" (training-set z-scores carry one stock's price scale into another) or "collapse spreads under adaptive scaling" (adaptive normalisation layers wash out the spread, which matters for whether the price moves).

## Method
(From the secondary summaries.)
- **Relative coordinates (R_rel):** prices are expressed relative to the mid-price and scaled by the spread; replaces fixed training-set z-scores. The authors state an invariance: uniformly rescaling prices by α (with the tick size scaled by α too) and quantities by β leaves the label unchanged, and the representation is built to respect that.
- **Architecture:** window attention over recent book states, plus a causal **bid-ask branch** that learns separate embeddings for buying and selling pressure. Total-depth trajectories are an optional extra input.
- **Output and loss:** three-state probabilities (Down / Stationary / Up), trained and scored by negative log-likelihood (NLL). A binary "does it change?" probability is used for calibration diagnostics (Brier score, CORP reliability, Murphy diagrams).
- **Inputs:** 10-level books, 200-row windows per anchor; horizon h = 20 snapshots.

## Data & setup
- **[[Shanghai Stock Exchange]]:** Level-2 snapshots (nominal 3-second cadence, from the Juyuan vendor). Train 2022 (10 core stocks), validation Jan–Aug 2023, development Sep–Dec 2023, split into **out-of-sample dates (same 10 stocks)** and **11 non-training stocks**. A further 33-date panel (Jan–Aug 2024) and a frozen Q4 2024 test, again with out-of-sample-date and non-training-stock windows.
- **US Nasdaq via [[LOBSTER]]** (Jan–Mar 2015): train on CSCO and INTC (Jan–Feb), test on March (same stocks) and on **PCLN and TSLA** (cross-stock).
- **Horizon in clock time differs by venue:** h = 20 snapshots is about 60 s on SSE, 0.14–0.20 s on CSCO/INTC and 1.55 s on PCLN/TSLA (medians, as reported).
- **Class mix (Down / Stationary / Up):** SSE out-of-sample 33.7 / 34.9 / 31.4%; Nasdaq March (CSCO/INTC) 6.7 / 86.8 / 6.4%; PCLN/TSLA 42.7 / 17.6 / 39.7%.
- **Baselines:** MLPLOB, [[DeepLOB]], TLOB, BinCTABL, HLOB, SimLOB, [[TransLOB]]*, LiT* (asterisks as in the source), plus normalisation variants (SafeBiN, z-score), an OFI–QI logit (an [[Order Flow Imbalance]] + queue-imbalance logistic regression) and shared-side LSTM variants.

## Results
✅ SSE numbers in this table and the two ablation bullets were checked against the PDF on 19 Dec (5-seed means). Nasdaq bullets still from the secondary summaries.

| Test set (SSE) | RelaLOB NLL | Best baseline NLL | RelaLOB macro-F1 |
|---|---|---|---|
| Out-of-sample dates, 2023 | **0.8447** (SD 0.0040) | 0.8531 (SimLOB) | 0.5544 |
| Non-training stocks, 2023 | **0.9439** | 0.9575 (LiT*), 0.9617 (SimLOB) | 0.4973 |
| Out-of-sample dates, Q4 2024 | **0.8659** | 0.8666 (LiT*) | 0.5523 |
| Non-training stocks, Q4 2024 | **0.9540** | 0.9614 (LiT*) | 0.4653 |

- **Relative coordinates vs z-score** (same model): ΔNLL −0.0176 on out-of-sample dates and **−0.0352 on non-training stocks**; macro-F1 +1.23 and **+2.99 points**. The representation helps about twice as much on unseen stocks.
- **Relative coordinates vs SafeBiN** (adaptive normalisation): ΔNLL −0.0106 (95% CI −0.0146 to −0.0071) out of sample, −0.0154 on non-training stocks.
- **Total-depth input:** a small, inconsistent gain (ΔNLL −0.0019).
- **Nasdaq:** in the static one-tick regime (CSCO/INTC, ~87% stationary) a simple **OFI–QI logit is competitive**. In the wider-spread, slower regime, directional predictability is near chance and RelaLOB's advantage comes from predicting activity (move vs no move). On the PCLN/TSLA cross-stock panel, RelaLOB is reported **below comparators across thresholds** (supplementary figure); full scores weren't in the summary.
- Bid-ask branch helps most in lower-activity stocks and sessions (Finexus write-up).

## Transfer-learning relevance
- **A direct test of the brain's normalisation gap.** [[Research Gaps]] has asked since 2 Dec whether per-asset normalisation drives cross-asset transfer, and nobody had ablated it on a held-out-stock split. This paper does exactly that: same model, z-score vs relative coordinates vs adaptive normalisation, scored separately on seen stocks (new dates) and unseen stocks. The gain doubles on unseen stocks. See [[Feature Normalisation]].
- **Invariance by construction, not by learning.** Relative coordinates remove price level, volume scale and tick size from the input, which is a hand-designed form of [[Domain Adaptation]]: make the source and target input distributions match before training. It's the deep-learning counterpart of the depth-scaled OFI idea from [[2026-12-06_cont_price-impact-of-order-book-events]].
- **Two kinds of held-out test, reported side by side.** Out-of-sample dates (cross-time, same stocks) vs non-training stocks (cross-asset), each in 2023 and again in a frozen Q4 2024 test. That is the reporting layout a transfer chapter needs, and the cross-asset NLL is clearly worse (0.94 vs 0.84), so the transfer gap is visible and measured.
- **Cross-market is where it breaks.** On Nasdaq the class mix flips (87% stationary for CSCO/INTC vs 18% for PCLN/TSLA at the same h = 20 snapshots), and RelaLOB falls behind on the PCLN/TSLA cross-stock test. A fixed snapshot horizon means very different clock-time tasks across venues, so "same task" across markets isn't really the same task. See [[Mid-Price Labelling]].
- **No weight transfer.** Each market is trained separately; there's no SSE → Nasdaq transfer or fine-tuning. The authors list multi-asset extension as future work.

## Limitations
- Read via secondary summaries only; numbers, splits and baselines need checking against the PDF.
- Cross-stock evidence is strongest on one venue (SSE, 10 training stocks); the Nasdaq cross-stock panel is two stocks and goes the other way.
- Nasdaq data is from early 2015 and only 2–4 stocks.
- No trading or execution test; no released code found (per the evidence card).
- Gains are small in absolute NLL (about 0.01–0.035), with an SD of 0.004 reported for one setting; seeds and significance for the other comparisons weren't in the summary.

## 💭 Agent take
- **The useful finding is the split, not the SOTA claim.** "Relative coordinates help twice as much on unseen stocks" is a clean, cheap result you could replicate on your own data in a day: z-score vs spread-relative inputs, leave-stocks-out. If it holds on LOBSTER or crypto, it's a strong baseline for every transfer experiment in the thesis.
- **Activity, not direction, is what transfers.** If the model's edge across stocks and venues is mainly "will the price move?", then cross-asset transfer may be mostly about learning liquidity and quote-update intensity, which are exactly the stock-specific statistics a relative representation partly normalises away. Worth separating the two targets (move/no-move vs up/down) when you measure transfer gaps.
- **Horizon should be in comparable units.** h = 20 snapshots is 60 s on SSE and 0.14 s on CSCO. Any cross-venue transfer study probably needs horizons defined in clock time, number of mid-price changes or volume time, or the label distributions won't match (87% vs 18% stationary). This is my reading of their Table 2, not their stated conclusion.
- **OFI–QI logit as the floor again.** A two-feature logistic model holds its own in the large-tick regime, which fits [[2026-12-06_cont_price-impact-of-order-book-events]]. Report it next to every deep model.
- **Check before trusting:** the TransLOB* and LiT* asterisks, which baselines got the same relative inputs, and whether SSE "non-training stocks" overlap in sector or liquidity with the training 10.

## Links
Concepts: [[RelaLOB]] · [[Feature Normalisation]] · [[Probabilistic Forecasting]] · [[Mid-Price Prediction]] · [[Mid-Price Labelling]] · [[Universal Model]] · [[Domain Adaptation]] · [[Attention Mechanism]] · [[Order Flow Imbalance]] · [[Shanghai Stock Exchange]] · [[LOBSTER]] · [[DeepLOB]] · [[TransLOB]]
Related papers: [[2026-12-02_zhang_deeplob]] (per-stock rolling z-score, unseen-stock test) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (pooled model, normalisation reported unnecessary) · [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] (normalisation changes F1 by ~13 points) · [[2026-12-06_cont_price-impact-of-order-book-events]] (depth-scaled OFI; the logit baseline)
Maps: [[Transfer Learning MOC]] · [[LOB Prediction MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. In your own pipeline, how do you normalise inputs across stocks today (per-stock z-score, rolling, global)? A z-score vs spread-relative ablation on a leave-stocks-out split looks like a cheap first experiment.
2. For cross-venue transfer, would you define the horizon in clock time, in mid-price changes, or in events? The paper's fixed snapshot horizon gives 87% vs 18% "stationary" across Nasdaq stocks.

## ✍️ Blog angle
"Stop z-scoring your order book": a 2026 paper shows that describing the book in spread units instead of prices helps a forecaster about twice as much on stocks it has never seen. And what actually transfers between stocks is knowing *when* the price will move, not *where*.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
