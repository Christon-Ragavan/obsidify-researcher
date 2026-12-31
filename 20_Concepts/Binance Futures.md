---
type: concept
aliases: [Binance, Binance USD-M, Binance perpetuals, Binance-Futures, USD-M perpetual futures, crypto perpetual futures, Tardis]
tags: [concept, dataset, venue, crypto]
---
# Binance Futures

## Definition
Binance's USD-margined perpetual futures market (BTCUSDT, ETHUSDT, SOLUSDT and many smaller coins), traded 24/7 through a central limit order book. Researchers usually get historical trades and book snapshots through vendors such as Tardis, so multi-level book data for many assets is relatively easy to obtain.

## Why it matters for LOB / transfer learning
One venue with many assets that share rules but differ a lot in price level, liquidity and volatility: a natural testbed for cross-asset transfer (train on major coins, test on smaller or newer ones), and for cross-regime transfer, since crypto regimes change quickly. Transfer *to* or *from* equity LOBs (Nasdaq via [[LOBSTER]]) is a cross-asset-class test the brain's papers have only started on.

## Papers
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: USD-M crypto futures trade tapes (Binance per the v1 model card) make up most of [[TickSSM]] 3's pre-training shards; zero-shot tests on held-out BTC/ETH days and an unseen coin (SUIUSDT, 60 days).
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: top-10-level book snapshots from Tardis (first day of each month, 2025) merged with trades. Trained on BTC/ETH/SOL; tested on unseen DOGE/XRP (Jun 2025) and SUI/AVAX (Aug and Oct 2025).

## Related concepts
[[Limit Order Book]] · [[LOBSTER]] · [[Universal Model]] · [[Non-Stationarity]] · [[Transaction Costs]]
