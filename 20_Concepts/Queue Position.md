---
type: concept
aliases: [queue position estimation, queue-position estimation, queue ahead, volume ahead, queue priority, position in queue]
tags: [concept, microstructure, execution]
---
# Queue Position

## Definition
The volume resting ahead of a limit order at its price level under price-time (FIFO) priority. The order fills only once that volume has traded or been cancelled. A [[Level-3 Order Book Data|Level-3]] feed shows it exactly; a Level-2 feed only shows the total size per level, so each cancellation at your price could be ahead of you or behind you and the position has to be estimated.

## Why it matters for LOB / transfer learning
It's an execution quantity, not a price forecast, but it is a clean test bed for transfer: the target is mechanical and comparable across stocks and venues, ground truth exists wherever order-level data exists, and the same estimator can be trained on one asset and run on others. It also shows how labels available on one data tier (L3) can train a model that runs on a cheaper tier (L2), a pattern that could carry over to LOB prediction on L2-only venues.

## Papers
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: an O(1) online estimator with a learned "cancel came from ahead" probability, trained on L3 labels with [[DAgger]]. Median error across 71 Nasdaq stocks 6.57% (pessimistic rule) → 2.98%; an AAPL-trained model transfers zero-shot to the 71 stocks (3.47%) and to CME E-mini futures (5.2%, same as an ES-trained model). Errors are highest on large-tick books.

## Related concepts
[[Limit Order Book]] · [[Level-3 Order Book Data]] · [[DAgger]] · [[Order Flow Imbalance]] · [[Handcrafted LOB Features]] · [[Universal Model]] · [[LOBSTER]]
