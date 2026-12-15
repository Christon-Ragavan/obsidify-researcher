---
type: concept
aliases: [order book simulation, LOB simulator, market simulator, generative LOB model, market simulation]
tags: [concept]
---
# LOB Simulation

## Definition
Generating realistic limit order book dynamics, either with agent-based models (many rule-based traders interacting through a matching engine) or with learned generative models trained on real order-book data. "Agent-responsive" simulators also predict how the book reacts to an agent's own orders.

## Why it matters for LOB / transfer learning
Simulators give counterfactuals that real data can't ("what if I had sent this order?"), so they can test whether a predictor's signal survives its own [[Price Impact]]. Generative LOB models are also pre-trained models in their own right, and adapting them to new conditions is a transfer problem. Different from [[Backtesting]], which replays historical data without market reaction.

## Papers
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: PAR-FM, a [[Flow Matching]] simulator split into a passive no-action path and a gated action residual. Adapted to four unseen market-order sizes in [[ABIDES]]; FI-2010 and LOBench-derived snapshots used as diagnostics. Abstract only.

## Related concepts
[[ABIDES]] · [[Flow Matching]] · [[Price Impact]] · [[Backtesting]] · [[Limit Order Book]]
