---
type: concept
aliases: [OFI, order flow imbalance, order-flow imbalance, net order flow]
tags: [concept]
---
# Order Flow Imbalance

## Definition
The net change in supply and demand at the best quotes over an interval: queue additions at the bid and removals at the ask count positive, and the reverse counts negative. Limit orders, market orders and cancellations all count. Defined by Cont, Kukanov & Stoikov from Level I data (best bid/ask prices and sizes) as a sum of per-update contributions e_n.

## Why it matters for LOB / transfer learning
It explains most short-horizon mid-price changes with a simple linear relation, and that relation's slope scales roughly as 1 / depth across stocks. So OFI divided by depth is a candidate **stock-invariant feature**, and a cheap baseline that any deep cross-asset model should beat. It also suggests a continuous pre-training target (next-interval OFI) that is defined for every asset.

## Papers
- [[2026-12-06_cont_price-impact-of-order-book-events]]: introduces OFI. Over 10-second intervals it explains 65% of mid-price variance on average across 50 US stocks (trade imbalance: 32%), with slope ≈ c / depth^λ, λ̂ = 0.98.
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: [[FI-2010]]'s 144 hand-crafted features contain no OFI.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: an OFI + queue-imbalance logistic regression is competitive with deep models in Nasdaq's static one-tick regime (CSCO/INTC).
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: rolling OFI (5 / 30 / 300 s) is an input, and future OFI is one of five forecast targets. Zero-shot OFI correlations +0.222 to +0.113 on held-out BTC/ETH days (best among methods), and 5 s OFI +0.254 on a futures probe. Computed from trades, not book queues.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: forecasting future order-flow aggregates (AAF) is the pre-training objective that makes [[LOBRE]]'s frozen representation useful, +0.055 Macro-F1 over masked modelling alone. Close to the "OFI as a pre-training target" idea, though the exact aggregates aren't given in the abstract.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: multi-level Cont–Kukanov–Stoikov OFI at levels 1 / 3 / 5 / 10 plus trade OFI as causal input features, and future OFI as one of the forecast targets (L2 Binance perpetuals).

## Related concepts
[[Price Impact]] · [[Limit Order Book]] · [[Handcrafted LOB Features]] · [[Mid-Price Prediction]] · [[Feature Normalisation]] · [[TickSSM]] · [[LOBRE]]
