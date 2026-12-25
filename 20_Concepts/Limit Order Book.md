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
- [[2026-12-02_zhang_deeplob]]: the 100 most recent snapshots of 10 levels (price and volume on both sides) as a 100×40 image-like input.
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: 10-level Helsinki book summarised every 10 events as 144 [[Handcrafted LOB Features]]; no order-flow sequence.
- [[2026-12-06_cont_price-impact-of-order-book-events]]: Level I only (best bid/ask prices and sizes from TAQ). Net queue changes at the best quotes ([[Order Flow Imbalance]]) explain most 10-second mid-price changes.
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: compares the Level-2 view (total size per price level) with the Level-3 view (individual orders in time priority). The L2 view hides where cancellations sit in the queue, which is what the paper learns to estimate ([[Queue Position]]).

## Related concepts
[[Mid-Price Prediction]] · [[FI-2010]] · [[LOBSTER]] · [[Long Memory]] · [[London Stock Exchange]] · [[Convolutional Neural Network]] · [[Handcrafted LOB Features]] · [[Nasdaq Nordic]] · [[Order Flow Imbalance]] · [[Price Impact]] · [[NYSE TAQ]] · [[Level-3 Order Book Data]] · [[Queue Position]]
