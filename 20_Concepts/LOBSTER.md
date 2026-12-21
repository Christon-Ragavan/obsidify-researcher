---
type: concept
aliases: []
tags: [concept]
---
# LOBSTER

## Definition
A data service that reconstructs limit order books for Nasdaq stocks from exchange message data. It's widely used in academic LOB research.

## Why it matters for LOB / transfer learning
Many stocks and dates make it a natural source for cross-asset and cross-period transfer experiments.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: uses LOBSTER-reconstructed Nasdaq Level III data for ~1,000 stocks, 2014–2017.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: builds LOB-2021 (1–15 July 2021) and LOB-2022 (1–15 Feb 2022) for 6 Nasdaq stocks (SOFI, NFLX, CSCO, WING, SHLS, LSTR), sampled every 10 events, 10 levels. Not released; recipe in [[LOBCAST]].
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: Nasdaq Jan–Mar 2015; trains on CSCO/INTC, tests on March and on PCLN/TSLA (cross-stock).
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: uses three public LOBSTER sample days from 2012 (AAPL, MSFT, SPY) as an unseen-equities venue. HAR leads there (+0.395 RankIC vs +0.168 zero-shot); the author blames the tiny equity sample.

## Related concepts
[[Limit Order Book]] · [[FI-2010]] · [[LOBCAST]] · [[Shanghai Stock Exchange]] · [[TickSSM]] · [[Level-3 Order Book Data]]
