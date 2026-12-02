---
type: concept
aliases: [LSE, LSE LOB data]
tags: [concept, dataset]
---
# London Stock Exchange

## Definition
The UK's main equity exchange. In LOB research, "LSE data" usually means proprietary limit order book quotes for FTSE stocks, as used by the Oxford-Man Institute group. It is not a public benchmark like [[FI-2010]].

## Why it matters for LOB / transfer learning
A second venue besides Nasdaq, so it is one half of any Nasdaq ↔ LSE cross-market transfer test. Because the data isn't public, results on it can't be reproduced directly.

## Papers
- [[2026-12-02_zhang_deeplob]]: 12 months of 2017 (08:30–16:00), over 134 million samples. Trains on LLOY, BARC, TSCO, BT, VOD and tests transfer on GLEN, HSBC, CNA, BP, ITV.

## Related concepts
[[Limit Order Book]] · [[FI-2010]] · [[LOBSTER]]
