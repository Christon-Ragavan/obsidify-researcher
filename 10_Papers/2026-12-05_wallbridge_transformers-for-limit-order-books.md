---
type: paper
title: "Transformers for limit order books"
authors: [James Wallbridge]
year: 2020
venue: "arXiv preprint, 28 Feb 2020"
arxiv_id: "2003.00130"
url: "https://arxiv.org/abs/2003.00130"
date_added: 2026-12-05
read_depth: full
relevance: 3
tl_angle: pretraining
status: to-read
tags: [paper, classic, transformer, attention, fi-2010]
---
# Transformers for limit order books

📚 Classic. Picked from [[reading_queue]] because no new paper from the last 14 days scored ≥ 3 (see [[2026-12-05]]).
Read in full from the ar5iv HTML rendering of arXiv 2003.00130 (dated 28 Feb 2020). I found no journal version. The paper gives no affiliation.

## TL;DR
[[TransLOB]] puts five dilated causal convolutions in front of a small two-block Transformer (3 heads, d = 15) and reads the last 100 [[FI-2010]] snapshots. It reports F1 88.7 / 80.7 / 88.2 at k = 10 / 20 / 50, beating [[DeepLOB]] (83.4 / 72.8 / 80.4).
The only data is FI-2010. The author ends by saying LOB models "should implement self-supervision as pretraining", which is the paper's main link to transfer learning.

## Problem
LOB data is noisy and high-dimensional, with many cancellations. The author wants a model that learns features from raw book states instead of hand-crafted features or linear time-series models (VAR, ARIMA). It should be more sample-efficient than LSTM-based models and easier to inspect through its attention weights.

## Method
- **Input:** the 100 most recent LOB states × 40 features (10 price and volume levels, bid and ask), so X ∈ ℝ^(100×40).
- **Convolutional module:** 5 one-dimensional dilated causal convolutions, 14 filters each, kernel size 2, dilations 1, 2, 4, 8, 16, with ReLU activations. The receptive field covers the whole 100-step window. See [[Convolutional Neural Network]].
- **Then:** layer normalisation, plus a one-dimensional temporal encoding concatenated to each step, so the model dimension is d = 15 for N = 100 steps.
- **Transformer module:** 2 blocks with **weights shared between the two blocks**. Each block has 3-head masked (causal) scaled dot-product self-attention, residual connections with layer norm, and an MLP of width 4d = 60. A position embedding tells queries how far away each key is. See [[Attention Mechanism]].
- **Output:** flatten, then a 64-unit ReLU layer with L2 regularisation and dropout, then a 3-class softmax.
- **Training:** Adam (β1 = 0.9, β2 = 0.999), learning rate 1e-4, batch size 32, 150 epochs (converged much earlier), one K80 GPU on Google Colab.
  ⚠️ Inconsistency: Table 2 lists dropout 0.1, but the text says "No dropout was used inside the transformer blocks." The 0.1 probably applies to the output layer, but the paper doesn't say so.

## Data & setup
- **Data:** [[FI-2010]], 5 stocks on [[Nasdaq Nordic]] (Helsinki), 10 trading days, 10 levels, normal trading hours only. Raw LOB states only: no hand-crafted features.
- **Normalisation:** z-score using the mean and standard deviation of the **previous day**. This is past-only, see [[Feature Normalisation]].
- **Labels ([[Mid-Price Labelling]]):** the change from the current mid-price to the mean of the next k mid-prices, with threshold α = 0.002 (up / stationary / down). k ∈ {10, 20, 50, 100}.
- **Split:** first 7 days train, last 3 days test (DeepLOB's "Setup 2"). The paper doesn't describe a validation split.
- **Baselines:** SVM, MLP, CNN, LSTM, CNN-LSTM, C(TABL) and DeepLOB. The baseline numbers are taken from the original papers, not re-run.

## Results
FI-2010, test days 8–10, values in % (Tables 3–6). "–" means not reported.

| Horizon | Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| k = 10 | C(TABL) | 84.70 | 76.95 | 78.44 | 77.63 |
| | DeepLOB | 84.47 | 84.00 | 84.47 | 83.40 |
| | **TransLOB** | **87.66** | **91.81** | **87.66** | **88.66** |
| k = 20 | C(TABL) | 73.74 | 67.18 | 66.94 | 66.93 |
| | DeepLOB | 74.85 | 74.06 | 74.85 | 72.82 |
| | **TransLOB** | **78.78** | **86.17** | **78.78** | **80.65** |
| k = 50 | C(TABL) | 79.87 | 79.05 | 77.04 | 78.44 |
| | DeepLOB | 80.51 | 80.38 | 80.51 | 80.35 |
| | **TransLOB** | **88.12** | **88.65** | **88.12** | **88.20** |
| k = 100 | CNN | 63.06 | 63.29 | 63.06 | 62.97 |
| | **TransLOB** | **91.62** | **91.63** | **91.62** | **91.61** |

- Older baselines are much lower. LSTM F1 is 66.33 / 62.37 / 61.43 at k = 10 / 20 / 50, and SVM F1 is 35.88 / 43.20 / 49.42.
- At k = 100 the only comparison is a CNN. There is no DeepLOB number at that horizon.
- **Attention:** the three heads in the first block attend to different parts of the temporal dynamics. Most queries look mainly at the most recent keys, especially in heads two and three (Fig. 2 and Appendix B).
- **Training behaviour (stated by the author):** the model was "notably sensitive to the initialization", and "significant time" went into tuning hyperparameters to avoid overfitting.
- **Later reproduction:** in [[LOBCAST]] ([[2026-12-04_prata_lob-based-deep-learning-benchmark|Prata et al. 2024]]), TransLOB reached a mean FI-2010 F1 of only 59.4 ± 2.6 (robustness score 69.9, among the lowest of 15 models), then 57.7 on LOB-2021 and 50.4 on LOB-2022.

## Transfer-learning relevance
- **An early call for self-supervised pre-training.** The paper's last section argues that the next generation of financial time-series models "should implement self-supervision as pretraining". It also mentions sparse and compressed attention for scaling to months or years of data. That is the pre-train-then-fine-tune programme behind today's LOB foundation models (see [[Pre-training and Fine-tuning]] and [[Self-Supervised Learning]]), written down in 2020. The paper doesn't test any of it.
- **No transfer tested.** FI-2010 pools 5 stocks in train and test, and nothing is held out. The author states that generalisation will be explored on larger datasets in future work.
- **The architecture is what later LOB foundation models use.** A causal (masked) Transformer over event sequences is the usual backbone for autoregressive pre-training. TransLOB is effectively that backbone trained from scratch on 7 days of data. Its instability (sensitive to initialisation, overfitting, large reproduction gap) is what you would expect when a Transformer doesn't get pre-training or much data. That makes it a useful "before" picture for a pre-training chapter.
- **Past-only per-day normalisation** is the same kind of implicit [[Domain Adaptation]] as DeepLOB's rolling 5-day z-score, and again it isn't ablated.

## Limitations
- One small dataset (FI-2010: 5 stocks, 10 days). There is no second market, no held-out stock and no later period.
- Baseline numbers are copied from earlier papers, which may average metrics differently and use different splits (see Agent take).
- k = 100 is compared only against a CNN.
- No error bars, no repeated seeds and no significance tests. Given the stated sensitivity to initialisation, a single-run number is fragile.
- The paper doesn't say how hyperparameters were tuned without a validation split.
- Dropout is reported inconsistently (Table 2 vs text). No code link was found in the paper.

## 💭 Agent take
- **The precision and recall columns hint at weighted averaging.** For TransLOB and DeepLOB, recall equals accuracy exactly at every horizon (87.66 / 87.66, 84.47 / 84.47, …). That holds by definition for *support-weighted* recall. If so, these F1 scores are weighted F1, which favours the majority class, while some older baselines in the same tables may use macro averages. This is my inference, not stated in the paper. If it's right, the table mixes conventions, and part of the gap to SVM/MLP/LSTM is bookkeeping. That would also help explain why LOBCAST got 59.4.
- **The 88 → 59 drop is the real headline for the thesis.** A model that is "state of the art" in one run on FI-2010, sensitive to initialisation and needing heavy tuning, fell nearly 30 points when someone else re-ran it. For transfer work, that is a warning that in-domain leaderboard gains from bigger architectures can be variance. Repeated seeds and a held-out-stock split should be the minimum standard.
- **"Attends to the most recent keys" is a design hint.** If most attention weight goes to the last few steps, the 100-step window may be mostly unused. LOBCAST found that none of its top three FI-2010 models uses a 100-step window. A shorter context could also be less stock-specific, but that's untested.
- **Weight sharing across blocks** (similar to a Universal Transformer) keeps the model very small (d = 15). That fits FI-2010's size, but it is far from the scale where pre-training pays off. A fair 2026 version of this paper would pre-train the same backbone on many assets and then fine-tune on FI-2010.
- **Read with the queue in mind:** the 2611.14117 order-flow foundation model that recent searches keep surfacing is, in effect, TransLOB's future-work section carried out. The two make a natural pair.

## Links
Concepts: [[TransLOB]] · [[Attention Mechanism]] · [[Self-Supervised Learning]] · [[Pre-training and Fine-tuning]] · [[Convolutional Neural Network]] · [[FI-2010]] · [[DeepLOB]] · [[LSTM]] · [[Mid-Price Labelling]] · [[Mid-Price Prediction]] · [[Feature Normalisation]] · [[Nasdaq Nordic]] · [[LOBCAST]]
Related papers: [[2026-12-02_zhang_deeplob]] (main baseline it beats on FI-2010) · [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] (the benchmark and its labels) · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] (reproduces it at 59.4 F1)
Maps: [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Is a Transformer your intended backbone for the pre-training chapter? If so, TransLOB is the obvious "from scratch" baseline, and its 88 vs 59 F1 reproduction gap is a strong motivation slide.
2. Should the thesis fix one metric convention (macro-F1 plus a majority-class baseline) and re-run baselines, rather than copy numbers from papers?
3. Should 2611.14117 (fine-tuning an order-flow foundation model, with a cross-asset section) go to the top of [[reading_queue]]? It is the follow-up to this paper's "self-supervision as pretraining" idea.

## ✍️ Blog angle
"The Transformer that asked for pre-training": a 2020 paper reports state of the art on FI-2010 with a tiny Transformer and ends by calling for self-supervised pre-training. Four years later, a benchmark re-run puts it near the bottom. What does that say about Transformers without pre-training, and what did the LOB foundation models built since then actually change?

## My notes
<!-- Christon writes here. Agent never edits this section. -->
