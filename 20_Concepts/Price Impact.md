---
type: concept
aliases: [market impact, price impact coefficient, impact coefficient, square-root law]
tags: [concept]
---
# Price Impact

## Definition
How much the price moves in response to order flow. It is often summarised by a coefficient (price change per unit of net order flow) or by a concave law in traded volume, such as the empirical "square-root law".

## Why it matters for LOB / transfer learning
Impact differs across assets and times of day mainly through liquidity (depth, spread, tick size). If impact can be normalised by an observable such as depth, models can share structure across assets and correct for regime shifts. Where it can't, for example in wide-spread, low-depth stocks, that is where cross-asset transfer should be expected to fail.

## Papers
- [[2026-12-06_cont_price-impact-of-order-book-events]]: the impact coefficient of [[Order Flow Imbalance]] is about inversely proportional to depth (λ = 1 not rejected for 35/50 stocks). It is ~5× higher at the open than at the close, explained by depth. The square-root law in volume is noisy (Ĥ ≈ 0.18) and is argued to be an aggregation artefact.
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: an agent-responsive LOB simulator learns the market's response to an agent's market order as a residual on top of the no-action path, and is adapted to unseen order sizes. In effect a learned impact model (agent's reading; the abstract doesn't use the term).

## Related concepts
[[Order Flow Imbalance]] · [[Limit Order Book]] · [[Non-Stationarity]] · [[Universal Model]] · [[LOB Simulation]]
