---
type: concept
aliases: [Deep LOB, DeepLOB model, CNN-LSTM LOB model]
tags: [concept, model]
---
# DeepLOB

## Definition
A deep model for [[Mid-Price Prediction]] from raw LOB snapshots (Zhang, Zohren & Roberts, 2019). Convolution blocks summarise the 10 price levels of each snapshot, an Inception module looks at several time scales, and an [[LSTM]] (64 units) feeds a 3-class softmax (up / stationary / down). About 60k parameters. Input: the last 100 LOB states × 40 features.

## Why it matters for LOB / transfer learning
It is the standard baseline in LOB deep learning, and most new models report against it on [[FI-2010]]. It is also one of the first LOB papers to run an explicit cross-stock transfer test (5 training stocks → 5 unseen stocks on the LSE), so it is the reference point for any cross-asset claim.

## Papers
- [[2026-12-02_zhang_deeplob]]: introduces the model. State of the art on FI-2010 at the time; on unseen LSE stocks, accuracy drops by at most 1.55 points.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: independent reproduction in [[LOBCAST]]. FI-2010 F1 71.4 vs 78.9 claimed; on new Nasdaq data 59.5 (LOB-2021, 4th) and 59.5 (LOB-2022, 1st). 1.31 ms inference.
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: used as the main baseline (F1 83.40 / 72.82 / 80.35 at k = 10 / 20 / 50, copied from the DeepLOB paper), which [[TransLOB]] reports beating at every horizon.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: one of the baselines for [[RelaLOB]] on SSE and Nasdaq (scores not in the secondary summary).
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: adapted DeepLOB used as a baseline on one-minute bars (no order book). Second best on rest-of-day volatility (QLIKE 0.1161 vs fine-tuned [[HERMES]] 0.1148).
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: a "fair" DeepLOB-GRU (359.4K parameters, same spatial encoder and book deltas, 2-layer GRU) is the strongest baseline: +782.0 bps net and the best jump AUROC (.719) in Jun 2025, −403.9 bps in Aug/Oct 2025.

## Related concepts
[[TransLOB]] · [[Convolutional Neural Network]] · [[LSTM]] · [[Mid-Price Labelling]] · [[Universal Model]] · [[Transfer Learning]] · [[LOBCAST]] · [[Attention Mechanism]] · [[RelaLOB]] · [[HERMES]]
