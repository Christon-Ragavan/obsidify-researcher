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

## Related concepts
[[Mid-Price Prediction]] · [[FI-2010]] · [[DeepLOB]]
