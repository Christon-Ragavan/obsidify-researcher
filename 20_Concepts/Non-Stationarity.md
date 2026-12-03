---
type: concept
aliases: [distribution shift, regime change]
tags: [concept]
---
# Non-Stationarity

## Definition
Statistical properties of the data change over time. In markets this comes from regimes, volatility changes, tick-size changes and market structure changes.

## Why it matters for LOB / transfer learning
It's the main reason LOB models degrade over time. In effect, transferring across time periods is transfer learning too.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: accuracy stays stable a year or more out of sample, and longer training windows beat shorter ones. The authors note this does not mean the data itself is stationary.
- [[2026-12-02_zhang_deeplob]]: handles drift by re-normalising inputs with a rolling 5-day window; out-of-sample accuracy on the last 3 months of 2017 is stable day to day.
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: drops auctions to avoid structural breaks and tests each fold on the next unseen day ([[Walk-Forward Validation]]), but the whole dataset spans only 10 days, so it can't show regime shift.

## Related concepts
[[Domain Adaptation]] · [[Mid-Price Prediction]] · [[Walk-Forward Validation]] · [[Feature Normalisation]]
