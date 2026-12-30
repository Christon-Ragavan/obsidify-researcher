---
type: concept
aliases: [path dependence, long-range dependence]
tags: [concept]
---
# Long Memory

## Definition
The next price move depends on a long stretch of past order flow and prices, not only on the current order book state. A Markovian model, which uses only the current state, misses this.

## Why it matters for LOB / transfer learning
It decides how much history a model needs as input, and so the context length that pre-trained LOB models need. Whether memory length differs between assets or regimes is a transfer question in its own right.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: an LSTM beats a feed-forward net. 5,000 lags (≈2 hours) beat 100 lags across 1,000 stocks.
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: session memory. Carrying an LSTM's state through the trading day (rather than resetting it per window) helps in every asset and horizon, at ≈ 1% extra latency (abstract only).

## Related concepts
[[LSTM]] · [[Limit Order Book]] · [[Non-Stationarity]] · [[Test-Time Adaptation]]
