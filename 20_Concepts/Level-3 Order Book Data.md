---
type: concept
aliases: [Level-3 data, Level III, L3 data, market-by-order, MBO, MBO data, message-level data, order message stream, ITCH messages]
tags: [concept, data]
---
# Level-3 Order Book Data

## Definition
Order-level (market-by-order) data: every individual message that changes the book, such as a new limit order, cancellation, modification or execution, usually with an order ID, side, price, size and timestamp. Level-1 data has only the best bid/ask, Level-2 aggregated volumes per price level, and Level-3 the full sequence of individual orders, from which Levels 1–2 can be rebuilt. Nasdaq's ITCH feed is the usual source; [[LOBSTER]] reconstructs books from it.

## Why it matters for LOB / transfer learning
Message streams are irregular in time and very long, but they are the rawest and most plentiful LOB data, and they need no labels to be useful for [[Self-Supervised Learning]]. Message-level encoders can be pre-trained on many assets and adapted to new ones. The catch for cross-market transfer is that not every venue sells Level-3 data, so a model that needs it can't be used everywhere.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: uses Nasdaq Level III data reconstructed by [[LOBSTER]] for ~1,000 stocks (2014–2017), turned into book states for a pooled LSTM.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: [[LOBRE]] tokenises raw Nasdaq Level-3 messages one per token and pre-trains a transformer on them without labels (abstract only).
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: uses Level-3 data as **labels**, not inputs. Exact queue-ahead volumes from Nasdaq (10-level LOBSTER data and full-depth AAPL replays) and CME (Databento market-by-order) supervise an estimator that runs on Level-2 data only. A route for L3-trained knowledge to reach L2-only venues.

## Related concepts
[[Limit Order Book]] · [[LOBSTER]] · [[Self-Supervised Learning]] · [[LOBRE]] · [[Order Flow Imbalance]] · [[Handcrafted LOB Features]] · [[Queue Position]] · [[DAgger]]
