---
type: concept
aliases: [backtest, trading simulation, profit analysis, profit simulation]
tags: [concept, protocol]
---
# Backtesting

## Definition
Running a trading rule driven by model predictions on historical data to measure economic results (profit, Sharpe ratio, drawdown) rather than classification metrics. Realism depends on what's modelled: fees, spread crossing, latency, position sizing and market impact.

## Why it matters for LOB / transfer learning
A model can look strong on F1 and still lose money once costs are included, so classification gains don't automatically mean economic gains. For transfer, the question becomes whether a transferred model is still *profitable* on the target asset, not just accurate. LOB backtests without fees mostly show upper bounds.

## Papers
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: backtests 15 models on LOB-2021 test days (13–15 July 2021, $10k, one share per trade, no fees). Only LSTR and NFLX are profitable, and returns track each stock's own daily move.

## Related concepts
[[Mid-Price Prediction]] · [[LOBCAST]] · [[Walk-Forward Validation]]
