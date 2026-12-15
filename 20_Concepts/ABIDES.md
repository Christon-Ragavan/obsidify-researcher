---
type: concept
aliases: [ABIDES simulator, Agent-Based Interactive Discrete Event Simulation]
tags: [concept]
---
# ABIDES

## Definition
An open-source, agent-based discrete-event market simulator with a matching engine and configurable populations of trading agents. Introduced in *ABIDES: Towards High-Fidelity Multi-Agent Market Simulation* (Byrd, Hybinette & Balch).

## Why it matters for LOB / transfer learning
Because it is a simulator, the same market can be replayed with and without an agent's action. That gives paired, ground-truth counterfactuals for training and scoring response models. The catch: results inside ABIDES only say something about real markets if the simulated agents are realistic (a sim-to-real transfer question).

## Papers
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: main testbed for PAR-FM. Paired outcomes score how well adapted models predict the market's response to four unseen market-order sizes.

## Related concepts
[[LOB Simulation]] · [[Limit Order Book]] · [[Backtesting]]
