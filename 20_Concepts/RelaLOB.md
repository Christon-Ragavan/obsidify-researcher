---
type: concept
aliases: [RelaLOB model, Relative-state Limit Order Book predictor, relative order book representation, relative coordinates]
tags: [concept, model]
---
# RelaLOB

## Definition
A probabilistic mid-price forecaster (Down / Stationary / Up) built on **relative coordinates**: each order-book level is described by its distance from the mid-price in units of the spread, so the input doesn't change when a stock's prices, volumes or tick size are rescaled. On top: window attention over recent book states and a causal bid-ask branch with separate embeddings for buying and selling pressure. Trained with negative log-likelihood.

## Why it matters for LOB / transfer learning
It builds cross-stock invariance into the input instead of hoping the network learns it. That makes it a natural baseline representation for cross-asset transfer, and the paper's ablation (relative vs z-score vs adaptive normalisation, on seen and unseen stocks) is the first clean normalisation-vs-transfer-gap test in the brain.

## Papers
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: introduces it. Best NLL on SSE stocks (0.8447 out-of-sample dates, 0.9439 non-training stocks, per a secondary summary); relative inputs beat z-scores by about twice as much on non-training stocks. Behind comparators on a Nasdaq cross-stock panel (PCLN/TSLA).

## Related concepts
[[Feature Normalisation]] · [[Probabilistic Forecasting]] · [[Attention Mechanism]] · [[Mid-Price Prediction]] · [[Universal Model]] · [[Domain Adaptation]] · [[DeepLOB]] · [[TransLOB]]
