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

## Related concepts
[[Domain Adaptation]] · [[Mid-Price Prediction]]
