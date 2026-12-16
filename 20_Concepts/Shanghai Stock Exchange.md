---
type: concept
aliases: [SSE, Shanghai exchange, China A-shares, Chinese A-share market]
tags: [concept, venue]
---
# Shanghai Stock Exchange

## Definition
Mainland China's largest stock exchange (A-shares). Its public Level-2 data comes as periodic order-book snapshots (nominally every 3 seconds, 10 levels) through data vendors, rather than as a full message-by-message feed like Nasdaq ITCH.

## Why it matters for LOB / transfer learning
A very different market from US Nasdaq ([[LOBSTER]]) or [[Nasdaq Nordic]]: snapshot cadence instead of event time, different tick-size and price-limit rules, and a large retail share. A fixed horizon of "k snapshots" means seconds to minutes here vs fractions of a second on Nasdaq, so SSE ↔ US transfer is a real cross-market test, both in the data and in what the label means.

## Papers
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: main dataset. 10 core training stocks (2022), with out-of-sample dates and 11 non-training stocks in 2023 and again in a frozen Q4 2024 test; h = 20 snapshots ≈ 60 s.

## Related concepts
[[Limit Order Book]] · [[LOBSTER]] · [[Nasdaq Nordic]] · [[London Stock Exchange]] · [[Mid-Price Labelling]]
