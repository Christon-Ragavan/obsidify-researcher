---
type: concept
aliases: [universal model, pooled model, multi-asset model, cross-asset model]
tags: [concept]
---
# Universal Model

## Definition
One model trained on pooled data from many assets, instead of a separate model for each asset. It is applied unchanged to any asset, including assets that were not in the training set.

## Why it matters for LOB / transfer learning
It is the simplest form of cross-asset transfer, and the baseline any transfer or domain adaptation method should beat. If one pooled model already generalises to unseen stocks, the question becomes where and why it stops working.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: a pooled LSTM trained on ~500 Nasdaq stocks beats stock-specific models and transfers to unseen stocks (25/25, +1.45% accuracy on average).

## Related concepts
[[Transfer Learning]] · [[Pre-training and Fine-tuning]] · [[Domain Adaptation]] · [[Non-Stationarity]]
