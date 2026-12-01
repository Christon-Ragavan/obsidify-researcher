---
type: concept
aliases: [LOB, order book]
tags: [concept]
---
# Limit Order Book

## Definition
The record of all outstanding buy (bid) and sell (ask) limit orders for an asset, organised by price level. It changes with every new order, cancellation and trade.

## Why it matters for LOB / transfer learning
It's the raw input for every model in this project. How an LOB is represented (levels, volumes, order flow) decides what a model can learn and how well that learning transfers.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: LOB state plus order flow history from ~1,000 Nasdaq stocks; prediction depends nonlinearly on bid/ask depth.

## Related concepts
[[Mid-Price Prediction]] · [[FI-2010]] · [[LOBSTER]] · [[Long Memory]]
