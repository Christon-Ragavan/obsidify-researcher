---
type: paper
title: "LOB-Based Deep Learning Models for Stock Price Trend Prediction: A Benchmark Study"
authors: [Matteo Prata, Giuseppe Masi, Leonardo Berti, Viviana Arrigoni, Andrea Coletta, Irene Cannistraci, Svitlana Vyetrenko, Paola Velardi, Novella Bartolini]
year: 2024
venue: "Artificial Intelligence Review 57(5), 2024. doi:10.1007/s10462-024-10715-4 (arXiv 2023)"
arxiv_id: "2308.01915"
url: "https://arxiv.org/abs/2308.01915"
date_added: 2026-12-04
read_depth: full
relevance: 4
tl_angle: cross-market
status: to-read
tags: [paper, classic, benchmark, reproducibility, fi-2010, lobster, generalisation]
---
# LOB-Based Deep Learning Models for Stock Price Trend Prediction: A Benchmark Study

📚 Classic. Picked from [[reading_queue]] because no new paper from the last 14 days scored ≥ 3 (see [[2026-12-04]]).
Read from arXiv v2 (19 Sep 2023, "under review"). The published version (Artificial Intelligence Review, 2024) was not checked, so numbers below are from v2.

## TL;DR
The authors re-run 15 deep LOB models in one framework ([[LOBCAST]]): on [[FI-2010]] the best reach F1 ≈ 0.70–0.83, but retrained on new [[LOBSTER]] data (6 Nasdaq stocks, July 2021 and Feb 2022) every model falls into a narrow 48–61 F1 band.
Rankings collapse, ensembles don't help, and several models can't reproduce their published numbers. The headline: FI-2010 results don't tell you how a model will do on a new market.

## Problem
Many deep models for [[Mid-Price Prediction]] report F1 above 80% on FI-2010, but often without code or full hyperparameters, and almost never on other data. The paper asks two things: are the published results **robust** (reproducible on FI-2010), and do the models **generalise** to newer, more complex LOB data?

## Method
- **[[LOBCAST]]:** an open-source PyTorch Lightning framework for preprocessing, training, evaluation and profit analysis of LOB models. Code: https://github.com/matteoprata/LOBCAST.
- **Models (15):** baselines MLP and LSTM, plus CNN1, CTABL, [[DeepLOB]], DAIN, CNNLSTM, CNN2, TransLOB, TLoNBoF, BinCTABL, DeepLOBAtt, DLA, ATNBoF, AxialLOB. Some had no public code and were reimplemented.
  ⚠️ The text is inconsistent about the baselines: the main text says MLP and CNN, Appendix B says MLP and LSTM.
- **Ensembles:** MAJORITY (majority vote weighted by each model's F1) and METALOB (an MLP meta-classifier trained on the models' predictions).
- **Scores:**
  - *Robustness score* = 100 − (|A| + S), where A is the mean difference between the F1 the original paper reported and the F1 LOBCAST observes on FI-2010, and S its standard deviation.
  - *Generalisability score*: the same formula, using LOB-2021 / LOB-2022 results.
- **Profit analysis:** a backtest with Backtesting.py (see [[Backtesting]]).

## Data & setup
- **FI-2010:** the standard benchmark (5 Helsinki stocks, 1–14 June 2010, 10 levels, one sample per 10 events). Split: first 7 days for training and validation (80/20), last 3 days for testing (DeepLOB's "Setup 2").
- **LOB-2021 and LOB-2022 (new, built from [[LOBSTER]]):**
  - 6 Nasdaq stocks chosen by clustering a pool of 630: SOFI, NFLX, CSCO, WING, SHLS, LSTR.
  - LOB-2021: 1–15 July 2021. LOB-2022: 1–15 February 2022, which the authors pick as a more volatile period (Ukraine crisis). 10 trading days each, 10 levels.
  - Sampled every 10 events, like FI-2010; z-score normalised. Input: the 40 raw features (prices and volumes, 10 levels, both sides).
  - Split 6 / 2 / 2 trading days (train / val / test) per stock, then the six stocks are **stacked into one dataset**. No stock is held out.
  - Not released (licensing); the generation process is described.
- **Labels ([[Mid-Price Labelling]]):** the FI-2010 formula (mean of the next k mid-prices vs the current one, threshold θ), k ∈ {1, 2, 3, 5, 10}. θ = 0.002 on FI-2010; the numeric θ for LOB-2021/2022 is not stated in the text I read.
- **Training:** hyperparameters from the original papers where available, otherwise a grid search (batch size 16–256, learning rate 1e-2 to 1e-5). For LOB-2021/2022, models were retrained with a fresh hyperparameter search at k = 5. Five seeds per model.
- **Metric:** F1 (headline), plus accuracy, precision and recall in the supplement.

## Results
Mean F1 (± std over seeds and horizons) as printed in the arXiv v2 summary table:

| Model | FI-2010 F1 | Robustness | LOB-2021 F1 | LOB-2022 F1 | Generalisability (2021 / 2022) |
|---|---|---|---|---|---|
| BinCTABL | **82.6** ± 7.0 | 99.7 | **61.2** ± 2.7 | 59.2 ± 3.3 | 73.5 / 72.3 |
| METALOB (ensemble) | 82.2 ± 7.3 | – | 55.9 ± 2.6 | 53.2 ± 1.5 | – |
| DLA | 73.4 ± 12.1 | 93.2 | 57.7 ± 3.7 | 56.6 ± 2.4 | 74.9 / 76.9 |
| AxialLOB | 73.4 ± 5.7 | 88.2 | 59.5 ± 3.3 | 58.6 ± 2.6 | 71.3 / 70.7 |
| DeepLOB | 71.4 ± 5.3 | 87.6 | 59.5 ± 3.0 | **59.5** ± 2.9 | 73.7 / 74.7 |
| CTABL | 69.6 ± 4.3 | 91.3 | 59.7 ± 2.7 | 58.1 ± 3.3 | 78.4 / 78.4 |
| DeepLOBAtt | 67.3 ± 9.0 | 81.2 | 60.1 ± 3.0 | 58.9 ± 2.8 | 75.7 / 74.5 |
| LSTM | 63.4 ± 3.6 | 95.5 | 56.9 ± 4.1 | 56.1 ± 2.8 | 85.9 / 88.8 |
| CNNLSTM | 63.2 ± 8.4 | 75.7 | 57.0 ± 3.3 | 56.8 ± 2.5 | 87.8 / 90.3 |
| MAJORITY (ensemble) | 60.0 ± 12.7 | – | 55.5 ± 2.3 | 47.9 ± 2.0 | – |
| TransLOB | 59.4 ± 2.6 | 69.9 | 57.7 ± 2.9 | 50.4 ± 6.1 | 64.2 / 56.4 |
| CNN1 | 58.1 ± 13.1 | 80.9 | 57.5 ± 3.0 | 57.1 ± 2.7 | 97.0 / 99.3 |
| DAIN | 55.6 ± 5.9 | 81.4 | 55.9 ± 4.4 | 54.1 ± 2.1 | 79.5 / 83.9 |
| CNN2 | 50.5 ± 17.3 | 70.5 | 55.5 ± 3.5 | 55.8 ± 3.2 | 86.6 / 88.6 |
| TLoNBoF | 49.7 ± 10.5 | 81.5 | 57.3 ± 2.9 | 54.2 ± 3.1 | 99.1 / 99.9 |
| MLP | 48.0 ± 2.6 | 91.8 | 55.5 ± 3.9 | 53.1 ± 2.5 | 95.0 / 96.6 |
| ATNBoF | 40.9 ± 7.7 | 66.1 | 53.1 ± 3.7 | 48.0 ± 6.9 | 80.9 / 81.2 |

- **Reproducibility:** many models fall short of their published F1. TransLOB and ATNBoF show the largest gaps. DeepLOB reproduces at 71.4 against the 78.9 ± 4.4 LOBCAST lists as its original figure.
- **Generalisation:** on LOB-2021/2022 all models land at roughly 48–61 F1. The best FI-2010 model, BinCTABL, loses ≈ 19.6 F1 points on average against its original claim (generalisability 73.5) but stays top on LOB-2021.
- **Attention:** five of the six best FI-2010 models use attention ([[Attention Mechanism]]). None of the top three uses a 100-step input window.
- **Instability:** some models diverged (F1 ≤ 33%) in about half of the hyperparameter-search runs.
- **Ensembles** don't beat the best single model; the authors' explanation is that the models agree with each other most of the time.
- **Per stock:** results vary a lot by stock. CSCO is the easiest, which the authors link (as a hypothesis) to its stationarity: 18 / 65 / 17% up / stable / down in training.
- **LOB-2022 vs 2021:** scores are generally lower in the more volatile 2022 period (conjecture by the authors).
- **Profit (LOB-2021 test days 13–15 July, $10k, one share per trade, no fees):** only LSTR and NFLX make money, and returns track each stock's own daily move.
- **Latency:** DeepLOB, DeepLOBAtt, AxialLOB, TransLOB and ATNBoF need milliseconds per inference (DeepLOB 1.31 ms), which the authors flag as possibly too slow for HFT.

## Transfer-learning relevance
- **Cross-market at the level of the recipe, not the weights.** Nothing is transferred: each model is retrained (with new hyperparameters) on LOB-2021 and on LOB-2022. What the paper tests is whether an *architecture's ranking* carries from one market (Helsinki 2010) to another (Nasdaq 2021/22). It mostly doesn't. That is a model-selection transfer result, and it matters for a thesis that picks its backbone from FI-2010 tables.
- **Still no cross-asset test.** Six stocks are pooled in train and test, exactly like FI-2010. So this paper, like [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting|Ntakaris et al.]], says nothing about unseen stocks. [[2026-12-02_zhang_deeplob|DeepLOB]] and [[2026-12-01_sirignano_universal-features-of-price-formation|Sirignano & Cont]] remain the only cross-stock evidence in the brain.
- **A cross-regime experiment left on the table.** LOB-2021 (calm) and LOB-2022 (volatile) share stocks and preprocessing, so "train 2021, test 2022" is a ready-made [[Non-Stationarity|regime-shift]] test. The paper doesn't run it (as far as the text says: each period has its own split).
- **Stock-level difficulty is a domain property.** The large per-stock spread (CSCO easiest) suggests that what a target stock looks like (class balance, stationarity, perhaps tick size) predicts how well any model will do on it. That's the kind of signal a transferability score would use.
- **Infrastructure.** [[LOBCAST]] already implements 15 models, the FI-2010 and LOBSTER pipelines and a backtester. It is the obvious harness for running leave-one-stock-out or cross-period splits.

## Limitations
- Weeks of data, not years (compute limits, stated by the authors); they think longer periods could change the generalisation picture.
- LOB-2021/2022 are not released, so the 48–61 band can't be checked without a LOBSTER licence.
- Hyperparameter search is limited (grid over batch size and learning rate only, tuned at k = 5).
- One labelling formula with a fixed threshold; the authors themselves say a fixed θ pushes low-return stocks towards "stable".
- The profit simulation ignores fees, spread costs and position sizing.
- Small inconsistencies (baselines MLP+CNN vs MLP+LSTM). arXiv v2 may differ from the published version.

## 💭 Agent take
- **The generalisability score measures stability, not quality.** TLoNBoF scores 99.1 and MLP 95.0, mostly because they were weak on FI-2010 already. When I cite this paper I'd use the raw LOB-2021/2022 F1, not the score.
- **The 48–61 band needs a floor.** With CSCO at 65% "stable" in training, always predicting "stable" would give a macro-F1 of about 26 (if the paper's F1 is macro-averaged, which I didn't confirm), but the per-stock class balance isn't reported for the other five stocks, so I can't say how far above a naive baseline the band sits. Worth computing before treating "~60 F1" as signal.
- **Weak models gain, strong models lose.** MLP goes from 48.0 to 55.5 and TLoNBoF from 49.7 to 57.3, while BinCTABL drops from 82.6 to 61.2. On new data, model choice moves F1 by about 8 points; on FI-2010 by about 40. That's consistent with the top FI-2010 results being partly FI-2010 overfitting, as the authors argue.
- **DeepLOB is the steady one.** It reproduces 7.5 points below its claim but ranks 1st on LOB-2022 and 4th on LOB-2021. For a thesis baseline, a model that's mid-pack everywhere is more useful than one that wins only FI-2010.
- **Ensembles failing is a transfer hint.** If 15 different architectures make the same mistakes on new data, the error is in the data/labels, not the model. That points at [[Mid-Price Labelling]] and the input representation, not at yet another architecture.
- **Reading-queue tie-in:** TransLOB (next in the queue) has one of the largest reproducibility gaps here (59.4 F1, robustness 69.9) and drops to 50.4 on LOB-2022. Good context for reading it tomorrow.

## Links
Concepts: [[LOBCAST]] · [[FI-2010]] · [[LOBSTER]] · [[DeepLOB]] · [[Attention Mechanism]] · [[Backtesting]] · [[Mid-Price Labelling]] · [[Mid-Price Prediction]] · [[Non-Stationarity]] · [[Feature Normalisation]] · [[Transfer Learning]] · [[Walk-Forward Validation]]
Related papers: [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] (the benchmark it re-runs) · [[2026-12-02_zhang_deeplob]] (reproduced: 71.4 vs 78.9 F1) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (the cross-stock evidence this paper doesn't add to)
Maps: [[Datasets & Benchmarks MOC]] · [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Do you plan to use LOBCAST as your experiment harness (it already has 15 models and a LOBSTER pipeline), or build your own? If LOBCAST, adding a leave-one-stock-out and a 2021 → 2022 split would be a small first contribution.
2. Do you have LOBSTER access? If so, the six LOB-2021/2022 stocks and dates are fully specified, so the datasets can be rebuilt.
3. Should the thesis report FI-2010 at all, given this paper's evidence that FI-2010 rankings don't carry over?

## ✍️ Blog angle
"15 models, one benchmark, one reality check": what happens when every famous LOB model is re-run on the same code, and then on new Nasdaq data. The F1 table shrinks from a 40-point spread to an 8-point one, and the leaderboard mostly dissolves.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
