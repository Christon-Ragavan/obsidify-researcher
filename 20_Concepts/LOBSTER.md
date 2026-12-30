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
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: 71 Nasdaq stocks, 10 levels, Mar–Jun 2026 (30 days each). Level-3 replays give exact queue positions; an AAPL-trained model transfers to the 71-stock panel zero-shot (median error 3.47% vs 3.64% for per-stock models).
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: 94 trading days of AAPL, TSLA and NVDA, used at the message level for a tokenizer study and a memory study on mid-price direction (dates and split not in the abstract).

## Related concepts
[[Limit Order Book]] · [[FI-2010]] · [[LOBCAST]] · [[Shanghai Stock Exchange]] · [[TickSSM]] · [[Level-3 Order Book Data]] · [[Queue Position]] · [[LOB Tokenization]]
