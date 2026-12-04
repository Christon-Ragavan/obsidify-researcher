---
type: paper
title: "Benchmark Dataset for Mid-Price Forecasting of Limit Order Book Data with Machine Learning Methods"
authors: [Adamantios Ntakaris, Martin Magris, Juho Kanniainen, Moncef Gabbouj, Alexandros Iosifidis]
year: 2018
venue: "Journal of Forecasting 37(8), 852–866 (arXiv 2017)"
arxiv_id: "1705.03233"
url: "https://arxiv.org/abs/1705.03233"
date_added: 2026-12-03
read_depth: full
relevance: 4
tl_angle: none
status: to-read
tags: [paper, classic, dataset, benchmark, fi-2010, nasdaq-nordic, baseline]
---
# Benchmark Dataset for Mid-Price Forecasting of Limit Order Book Data with Machine Learning Methods

📚 Classic. Picked from [[reading_queue]] because no new paper from the last 14 days scored ≥ 3 (see [[2026-12-03]]).

## TL;DR
The paper that introduced [[FI-2010]]: 10 days of 10-level LOB data for 5 Helsinki stocks (June 2010), turned into 144 hand-crafted features per sample, with 3-class mid-price labels at 5 horizons and a day-by-day anchored train/test protocol.
Two simple baselines (ridge regression and an RBF network) reach F1 of roughly 0.41–0.46 at best. The paper's lasting impact is the protocol, not the models.

## Problem
Before this paper, ML studies of LOB mid-price prediction used small or private datasets (the authors cite Kercheval & Zhang 2015 and Sirignano 2016), so methods couldn't be compared. The paper sets out to publish a public, normalised LOB dataset with a fixed evaluation protocol and baseline results.

## Method
- **Features (see [[Handcrafted LOB Features]]):** each sample is a 144-dimensional vector following Kercheval & Zhang (2015), in 9 groups:
  - u1: raw 10-level ask/bid prices and volumes
  - u2: spread and mid-price ("time-insensitive")
  - u3: price differences between levels
  - u4: mean prices and volumes
  - u5: accumulated differences
  - u6: time derivatives of prices and volumes ("time-sensitive")
  - u7: average intensity per event type
  - u8: relative intensity comparison
  - u9: limit activity acceleration
  The paper gives the formulas but not the dimension of each group; the total is D = 144.
- **Normalisation (see [[Feature Normalisation]]):** three released versions of the data: z-score, min-max and decimal precision (divide by 10^k so |x| < 1). The text doesn't say whether the statistics come from training data only.
- **Baselines:**
  - Ridge regression (RR), one-vs-rest targets (+1 / −1), solved in dual form; the ridge parameter is tuned by cross-validation (value not reported).
  - SLFN: a single-hidden-layer network whose hidden units are RBFs centred on k-means prototypes, output weights by regularised least squares. K, σ and λ are not reported.
  - Kernel SVMs were dropped as too expensive at this data size.

## Data & setup
- **Venue ([[Nasdaq Nordic]]):** Helsinki exchange, ITCH feed. One exchange on purpose, to avoid liquidity fragmentation.
- **Stocks:** Kesko (KESBV), Outokumpu (OUT1V), Sampo (SAMPO), Rautaruukki (RTRKS, delisted Nov 2014), Wärtsilä (WRT1V).
- **Period:** 1–14 June 2010, 10 consecutive trading days. Only events between 10:30 and 18:00 are kept; the opening auction and the end of day are dropped to avoid structural breaks. Results including auctions are promised but not given.
- **Sampling:** event-based, not clock-based. Each sample summarises 10 consecutive events (orders, executions, cancellations), giving 394,337 samples. ⚠️ The abstract says "≈4,000,000 time series samples"; this seems to count events (≈ 10 × 394k), but the paper doesn't reconcile the two numbers.
- **Labels (see [[Mid-Price Labelling]]):** relative change between the current mid-price and the mean of the next k mid-prices, for k = 1, 2, 3, 5, 10. Up if ≥ 0.002, down if ≤ −0.002, stationary otherwise. One fixed threshold for all five stocks.
- **Protocol (see [[Walk-Forward Validation]]):** day-based anchored forward cross-validation. Train on days 1..i, test on day i+1; the training set grows by one day per fold and stops at 9 days. Results are mean ± std over folds.
- **Metric:** accuracy, precision, recall and F1; F1 is the headline because classes are imbalanced.
- **Not stated:** whether models are trained per stock or on all five pooled, and whether normalisation uses only past data.

## Results
F1 (mean over folds) by label horizon k. RR = ridge regression, SLFN = RBF network.

| Normalisation | Model | k=1 | k=2 | k=3 | k=5 | k=10 |
|---|---|---|---|---|---|---|
| None (raw) | RR | 0.268 | 0.320 | 0.356 | 0.400 | 0.347 |
| None (raw) | SLFN | 0.262 | 0.260 | 0.270 | 0.327 | 0.290 |
| Z-score | RR | 0.410 | 0.440 | 0.433 | 0.427 | 0.416 |
| Z-score | SLFN | 0.327 | 0.327 | 0.389 | **0.459** | 0.410 |
| Min-max | RR | 0.272 | 0.368 | 0.357 | 0.417 | 0.348 |
| Min-max | SLFN | 0.291 | 0.367 | 0.370 | 0.432 | 0.377 |
| Decimal precision | RR | 0.277 | 0.315 | 0.330 | 0.405 | 0.349 |
| Decimal precision | SLFN | 0.297 | 0.385 | 0.393 | 0.438 | 0.399 |

- Fold-to-fold spread is large: e.g. raw RR at k=5 is 0.400 ± 0.093.
- On raw data at k=1, RR accuracy is 0.637 while F1 is only 0.268, which shows how much the stationary class dominates at short horizons.
- Normalisation matters more for the non-linear model: SLFN F1 at k=5 goes from 0.327 (raw) to 0.459 (z-score); RR moves by only a few points.
- The authors summarise the best results as "an average out-of-sample performance (F1) of, approximately, 46% for both methods". (Strictly, the best RR value in the tables is 0.440, so "46%" reads as the best case rather than an average.)

## Transfer-learning relevance
The paper doesn't frame anything as transfer, but it sets the stage for transfer work in three ways:
- **Cross-time, small scale.** Every fold tests on an unseen *later* day, so the protocol is a mini cross-time test. But it spans only 10 days of one month, so it can't show regime shift.
- **No cross-stock split.** All five stocks appear in both training and test data (as far as the text says), so FI-2010 results say nothing about generalising to unseen assets. Any thesis claim about transfer needs a different split or a different dataset.
- **Normalisation is a first-order choice.** The same model gains about 13 F1 points just from switching normalisation. In cross-asset transfer, per-asset normalisation is the simplest form of [[Domain Adaptation]], so this table is early evidence that preprocessing can matter as much as the model.

## Limitations
- One exchange, five mid/large-cap Finnish stocks, ten days in June 2010. A small, quiet slice of one market.
- The features have no order-flow (message-sequence) information, and hidden/iceberg volume is invisible. Stated by the authors.
- Auction periods are excluded, and the promised auction results are not provided.
- Hyperparameters (ridge λ, K, σ) are not reported, so the baselines can't be reproduced exactly from the text.
- Whether normalisation statistics include test-day data is not stated: a possible look-ahead issue.
- One fixed 0.002 threshold for all stocks and horizons; class balance therefore varies by stock and horizon.
- The "4,000,000 samples" vs "394,337 representations" mismatch.

## 💭 Agent take
- **Horizon units are a trap.** This paper says k = 1, 2, 3, 5, 10 "events", while [[2026-12-02_zhang_deeplob|DeepLOB]] reports FI-2010 at k = 10, 20, 50, 100. My reading is that each sample covers 10 events, so DeepLOB's k counts raw events and lines up with this paper's 1, 2, 5, 10 samples. I could not confirm that from either paper's text, so treat it as an assumption until checked against the released files.
- **DeepLOB's missing α is probably 0.002.** DeepLOB didn't report its threshold; if it used the labels shipped with FI-2010, it inherited this paper's 0.002. Again unconfirmed, but worth noting in [[Mid-Price Labelling]].
- **The benchmark everyone uses was never meant to test generalisation.** Five stocks and ten days is enough for a reproducible horse race, not for transfer claims. That makes FI-2010 a good *sanity check* for a thesis model and a poor *evidence base* for transfer.
- **A cheap transfer benchmark may be hiding inside FI-2010.** If the released files let you separate the five stocks, leave-one-stock-out training would give a tiny but public cross-asset test that anyone can reproduce. Worth checking.
- The baselines are linear and kernel-like. Later deep models (DeepLOB: F1 ≈ 0.77 at k=10 in its Setup 1) look dramatically better, but they also use different label horizons and the raw 40 features. Be careful when quoting "improvement over FI-2010 baselines".

## Links
Concepts: [[FI-2010]] · [[Nasdaq Nordic]] · [[Handcrafted LOB Features]] · [[Feature Normalisation]] · [[Walk-Forward Validation]] · [[Mid-Price Labelling]] · [[Mid-Price Prediction]] · [[Limit Order Book]] · [[Non-Stationarity]] · [[Domain Adaptation]]
Related papers: [[2026-12-02_zhang_deeplob]] (evaluates on this benchmark) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (the other early "large data" LOB study) · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] (re-runs 15 deep models on this benchmark and on new LOBSTER data)
Maps: [[Datasets & Benchmarks MOC]] · [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Have you looked at the released FI-2010 files: can the five stocks be separated? If yes, a leave-one-stock-out split would give you a small public cross-asset benchmark.
2. Will FI-2010 appear in your thesis only as a sanity check (to show your model is competitive), or do you plan to report transfer results on it?
3. For your own pipeline: compute normalisation statistics strictly from past data (like DeepLOB's rolling 5 days) and report that explicitly?

## ✍️ Blog angle
"The benchmark that taught LOB deep learning to count": what's really inside FI-2010 (5 Finnish stocks, 10 days, 144 features, one 0.002 threshold), why half the field's numbers come from it, and why it can't tell you whether a model generalises.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
