---
type: paper
title: "DeepLOB: Deep Convolutional Neural Networks for Limit Order Books"
authors: [Zihao Zhang, Stefan Zohren, Stephen Roberts]
year: 2019
venue: "IEEE Transactions on Signal Processing 67(11), 3001–3012 (arXiv 2018)"
arxiv_id: "1808.03668"
url: "https://arxiv.org/abs/1808.03668"
date_added: 2026-12-02
read_depth: full
relevance: 5
tl_angle: cross-asset
status: to-read
tags: [paper, classic, cnn, lstm, fi-2010, lse, baseline]
---
# DeepLOB: Deep Convolutional Neural Networks for Limit Order Books

📚 Classic. Picked from [[reading_queue]] because no new paper from the last 14 days scored ≥ 3 (see [[2026-12-02]]).

## TL;DR
A CNN + Inception + LSTM model reads the last 100 LOB snapshots (10 levels) and classifies the smoothed mid-price move as up / stationary / down. It beat all baselines of its time on [[FI-2010]] and holds stable accuracy on one year of London Stock Exchange data.
Trained on 5 LSE stocks, it works almost as well on 5 other stocks it never saw, which the authors read as evidence of "universal features".

## Problem
Hand-crafted LOB features and fixed parametric models struggle with LOB data, which is high-dimensional, noisy and non-stationary. The paper asks whether an end-to-end deep model can learn its own features from raw book states, beat the state of the art on the benchmark, stay stable on a large realistic dataset, and carry over to instruments outside its training set.

## Method
- **Input:** the 100 most recent LOB states, each with 40 features (10 levels × ask price, ask volume, bid price, bid volume), so X ∈ R^(100×40).
- **Convolution blocks** (16 filters each, Leaky ReLU with slope 0.01):
  1. 1×2 filters, stride (1,2): pair price with volume at each level.
  2. 1×2 filters, stride (1,2): combine bid and ask sides, giving micro-price-like features.
  3. 1×10 filters: integrate all 10 levels into one feature map per time step.
  Each block also has 4×1 convolutions along time. No pooling outside the Inception module, because pooling caused under-fitting in their tests.
- **Inception module** (32 filters per branch): parallel 1×1, 3×1 and 5×1 convolutions plus a max-pooling branch, concatenated. It looks at the extracted features over several time scales at once.
- **LSTM** with 64 units, then softmax over 3 classes. About 60k parameters in total. The authors note a 64-unit fully connected layer in place of the LSTM would need over 630k.
- **Training:** categorical cross-entropy, Adam (learning rate 0.01, epsilon 1), batch size 32, early stopping after 20 epochs without validation improvement. One Tesla P100.
- **Interpretability:** LIME on single examples, compared with a CNN baseline (CNN-I).

## Data & setup
- **Labels (see [[Mid-Price Labelling]]):** mid-price p_t = (best ask + best bid)/2. m₋ and m₊ are the means of the previous and next k mid-prices.
  - FI-2010: l_t = (m₊ − p_t)/p_t, horizons k = 10, 20, 50, 100.
  - LSE: l_t = (m₊ − m₋)/m₋, horizons k = 20, 50, 100. The authors switched because the first definition gave "rather stochastic" labels on LSE.
  - Up if l_t > α, down if l_t < −α, else stationary. **α is not given numerically in the paper.**
- **[[FI-2010]]:** 5 Nasdaq Nordic stocks, 10 trading days. Setup 1: 9 anchored forward folds (train on days 1..i, test on day i+1). Setup 2: train on days 1–7, test on days 8–10. FI-2010 is imbalanced; the LSE test period is "roughly balanced".
- **[[London Stock Exchange]] data:** 12 months of 2017, 08:30–16:00 only, "more than 134 million samples". First 6 months train, next 3 validation, last 3 test.
  - Training stocks: Lloyds (LLOY), Barclays (BARC), Tesco (TSCO), BT, Vodafone (VOD).
  - Transfer stocks (never trained on): Glencore (GLEN), HSBC, Centrica (CNA), BP, ITV.
  - Inputs z-scored **per instrument** with the mean and standard deviation of the previous 5 days.

## Results
Accuracy, precision, recall and F1 in %. The authors treat F1 as the main metric on FI-2010 because of class imbalance.

**FI-2010, Setup 1 (Table I)**, against C(TABL), the best baseline on F1:

| k | DeepLOB Acc / F1 | C(TABL) Acc / F1 |
|---|---|---|
| 10 | 78.91 / 77.66 | 78.01 / 72.84 |
| 50 | 75.01 / 74.96 | 74.81 / 74.32 |
| 100 | 76.66 / 76.58 | 74.07 / 73.52 |

At k = 10, two older baselines (MTR, MCSDA) report higher accuracy (86.08, 83.66) with much lower F1.

**FI-2010, Setup 2 (Table II):**

| k | DeepLOB Acc / F1 | C(TABL) Acc / F1 |
|---|---|---|
| 10 | 84.47 / 83.40 | 84.70 / 77.63 |
| 20 | 74.85 / 72.82 | 73.74 / 66.93 |
| 50 | 80.51 / 80.35 | 79.87 / 78.44 |

**LSE, out of sample (Table IV):**

| Stocks | k=20 Acc / F1 | k=50 Acc / F1 | k=100 Acc / F1 |
|---|---|---|---|
| Training stocks (LLOY, BARC, TSCO, BT, VOD) | 70.17 / 70.15 | 63.93 / 63.49 | 61.52 / 60.65 |
| **Unseen stocks** (GLEN, HSBC, CNA, BP, ITV) | 68.62 / 68.48 | 63.44 / 62.84 | 61.46 / 60.77 |

- **Transfer gap:** −1.55 accuracy points at k = 20, −0.49 at k = 50, −0.06 at k = 100 (agent's arithmetic from Table IV). Daily and per-stock accuracy (Fig. 6) is stable, with narrow spread.
- **Speed and size (Table III):** 0.253 ms per forward pass, ~60k parameters. CNN-I: 0.025 ms, 768k parameters.
- **Trading simulation:** one share per signal, executed at the mid-price, no transaction costs, positions closed each day. The authors report "consistent profits and significant t-values" on all stocks, with higher cumulative profit at longer horizons despite lower accuracy. Numbers are shown only in figures. The authors themselves say this is a measure of predictability, not a realistic strategy.
- **LIME:** on the example shown, DeepLOB uses most of the input, while CNN-I leaves most of it inactive (attributed to its max pooling and large first-layer filters). Only one example is shown.

## Transfer-learning relevance
- **Cross-asset, zero-shot:** the 5 → 5 LSE experiment is the paper the field cites for "DeepLOB transfers to unseen stocks". The authors call it "transfer learning" directly, and cite [[2026-12-01_sirignano_universal-features-of-price-formation|Sirignano & Cont]] as prior evidence of universal features.
- **Small source pool:** 5 source stocks vs ~500 in Sirignano & Cont, yet the transfer gap is still small. So a lot of LOB structure seems shared even with a tiny source domain.
- **Normalisation as implicit adaptation:** the per-instrument rolling z-score (previous 5 days) maps every stock into a common scale before the network sees it. That is a simple form of [[Domain Adaptation]]. Sirignano & Cont found normalisation unnecessary for their pooled LSTM, so the two papers disagree on how much it matters.
- **The standard baseline:** any new transfer method on LOB data will be compared with DeepLOB, so its transfer setup (same exchange, same period, unseen stocks) is the minimum test to beat.

## Limitations
- The transfer test has no in-domain baseline: there is no DeepLOB trained on GLEN, HSBC, CNA, BP and ITV to compare with. We know transfer ≈ source-stock accuracy, not whether it beats target-trained models (Sirignano & Cont did test this).
- Transfer is only across stocks on the same exchange and in the same test period. No cross-market, cross-asset-class or cross-period transfer.
- The two datasets use different label formulas, and α is not reported, so results can't be compared across datasets or reproduced exactly from the text.
- FI-2010 is short (10 days), down-sampled and from a less liquid market. The authors say Setup 1 is "not ideal" for deep learning because early folds have little training data.
- Trading results ignore costs and execute at the mid-price.
- LIME evidence is one example.

## 💭 Agent take
- The transfer gap shrinks as the horizon grows (−1.55 → −0.06). One reading: short-horizon moves depend more on stock-specific microstructure (tick size, queue sizes), while longer smoothed moves look more alike across stocks. Worth testing with per-stock tick size as a covariate.
- The 5-day rolling z-score deserves an ablation in your own work. If transfer depends on it, then "universal features" partly means "universal after normalisation", which is itself a domain adaptation choice.
- Compared with [[2026-12-01_sirignano_universal-features-of-price-formation|Sirignano & Cont]]: different market (LSE vs Nasdaq), different labels (smoothed 3-class vs next-move binary), different architecture (CNN front end vs pure LSTM), and both find small cross-stock transfer gaps. That robustness across setups is the strongest argument that some LOB structure really is shared.
- The FI-2010 headline numbers are what later papers quote. The [[reading_queue]] has LOBCAST (Prata et al. 2024), a re-implementation benchmark, which is the right place to check how well these numbers hold up.

## Links
Concepts: [[DeepLOB]] · [[Convolutional Neural Network]] · [[LSTM]] · [[Mid-Price Prediction]] · [[Mid-Price Labelling]] · [[Limit Order Book]] · [[FI-2010]] · [[London Stock Exchange]] · [[Transfer Learning]] · [[Universal Model]] · [[Domain Adaptation]] · [[Non-Stationarity]]
Related papers: [[2026-12-01_sirignano_universal-features-of-price-formation]] (cited by DeepLOB as prior evidence of universal features) · [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] (introduces the FI-2010 benchmark DeepLOB reports on) · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] (independent reproduction: 71.4 F1 on FI-2010, ≈ 59.5 on new Nasdaq data)
Maps: [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. In your experiments, will you train DeepLOB on the **target** stocks as well, so you can measure the transfer gap DeepLOB itself never reported (transferred vs in-domain)?
2. Do you have access to LSE data, or will your cross-asset tests run on [[LOBSTER]] / crypto? That decides which DeepLOB numbers you can compare with directly.
3. Should per-instrument normalisation be a fixed preprocessing step in your pipeline, or a variable you ablate?

## ✍️ Blog angle
"DeepLOB, five stocks and one surprising table": how a 60k-parameter CNN-LSTM trained on five London stocks predicted five others almost as well, and why that small Table IV launched the "universal features" idea in deep LOB research.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
