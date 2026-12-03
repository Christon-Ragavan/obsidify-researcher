---
type: concept
aliases: [NASDAQ OMX Nordic, Nasdaq Helsinki, Helsinki exchange, Nasdaq Nordic Helsinki]
tags: [concept, venue]
---
# Nasdaq Nordic

## Definition
Nasdaq's group of Nordic and Baltic exchanges (Helsinki, Stockholm, Copenhagen and others), which share one trading system and publish an ITCH order-level feed. In LOB research it is mostly known as the source of [[FI-2010]] (Helsinki stocks, June 2010).

## Why it matters for LOB / transfer learning
A third venue besides US Nasdaq ([[LOBSTER]]) and the [[London Stock Exchange]]. Its stocks are smaller and less liquid than large US names, so models moving between Nasdaq Nordic and US data face a real cross-market shift in liquidity, tick sizes and event rates.

## Papers
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: builds FI-2010 from Helsinki ITCH data for Kesko, Outokumpu, Sampo, Rautaruukki and Wärtsilä, 1–14 June 2010, 10:30–18:00 only.
- [[2026-12-02_zhang_deeplob]]: evaluates on FI-2010 (so on this venue) and separately on LSE data.

## Related concepts
[[FI-2010]] · [[Limit Order Book]] · [[London Stock Exchange]] · [[LOBSTER]]
