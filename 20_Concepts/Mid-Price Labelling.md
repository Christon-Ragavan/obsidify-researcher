---
type: concept
aliases: [label definition, smoothed labels, prediction horizon, labelling]
tags: [concept]
---
# Mid-Price Labelling

## Definition
How the target for [[Mid-Price Prediction]] is built from future mid-prices: the horizon k (events or time), whether prices are smoothed (averaged over a window), and the threshold α that separates "up" and "down" from "stationary". Event-time labels (the direction of the next mid-price change) are the main alternative.

## Why it matters for LOB / transfer learning
Accuracy numbers are only comparable when labels match. Changing k, the smoothing formula or α changes class balance and difficulty, so a "transfer gap" measured under one labelling can't be compared with another. A thesis that compares papers, or transfers across assets with different tick sizes, needs one fixed labelling protocol.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: binary direction of the next mid-price change in event time. No horizon or threshold.
- [[2026-12-02_zhang_deeplob]]: smoothed 3-class labels with horizons k = 10–100 events, and two different smoothing formulas for FI-2010 and LSE. α is not reported.
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: defines the FI-2010 labels: change from the current mid-price to the mean of the next k mid-prices, k = 1, 2, 3, 5, 10, one fixed threshold of 0.002 for all stocks. 💭 Agent reading (unconfirmed): each FI-2010 sample covers 10 events, so these k may correspond to DeepLOB's k = 10–100 raw events, and DeepLOB's unreported α may be this 0.002.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: reuses the FI-2010 formula on LOBSTER data (k = 1, 2, 3, 5, 10). The authors argue a fixed θ pushes low-return stocks to "stable" and suggest per-stock or adaptive thresholds; class-balancing thresholds didn't clearly help.
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: FI-2010 smoothed labels with α = 0.002, horizons k = 10, 20, 50, 100. 💭 Recall equals accuracy at every horizon, which suggests support-weighted metrics, so class imbalance across horizons affects the reported F1 (agent inference).
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: a fixed h = 20 snapshots gives very different tasks by venue: ≈ 60 s and 35% stationary on SSE, 0.14–0.20 s and 87% stationary on CSCO/INTC, 1.55 s and 18% stationary on PCLN/TSLA. 💭 Cross-venue transfer probably needs horizons in comparable units (agent reading).

## Related concepts
[[Mid-Price Prediction]] · [[FI-2010]] · [[DeepLOB]] · [[Walk-Forward Validation]] · [[LOBCAST]] · [[Probabilistic Forecasting]] · [[Shanghai Stock Exchange]]
