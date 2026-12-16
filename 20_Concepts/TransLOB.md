---
type: concept
aliases: [TransLOB model, Transformers for limit order books, LOB transformer]
tags: [concept, model]
---
# TransLOB

## Definition
A Transformer-based model for [[Mid-Price Prediction]] from raw LOB states (Wallbridge, 2020). Five dilated causal convolutions (14 filters, kernel 2, dilations 1–16) encode the last 100 snapshots × 40 features. A small causal Transformer follows: 2 blocks with shared weights, 3 heads, d = 15. A 64-unit layer then feeds a 3-class softmax (up / stationary / down).

## Why it matters for LOB / transfer learning
It was one of the first Transformers applied to LOB prediction, and its backbone, a masked (causal) self-attention model over event sequences, is the one later LOB foundation models pre-train. Trained from scratch on [[FI-2010]] only, it reported state-of-the-art F1, but it was sensitive to initialisation and reproduced poorly in [[LOBCAST]]. That makes it the reference "Transformer without pre-training" for any pre-train-then-fine-tune comparison.

## Papers
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: introduces it. FI-2010 F1 88.66 / 80.65 / 88.20 / 91.61 at k = 10 / 20 / 50 / 100. Calls for self-supervised pre-training as future work.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: independent re-run. FI-2010 mean F1 59.4 ± 2.6 (robustness 69.9), LOB-2021 57.7, LOB-2022 50.4.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: baseline for [[RelaLOB]], marked TransLOB* in the source (the summary doesn't say what the asterisk means). Scores not in the secondary summary.

## Related concepts
[[Attention Mechanism]] · [[Convolutional Neural Network]] · [[DeepLOB]] · [[Self-Supervised Learning]] · [[Pre-training and Fine-tuning]] · [[FI-2010]] · [[LOBCAST]] · [[RelaLOB]]
