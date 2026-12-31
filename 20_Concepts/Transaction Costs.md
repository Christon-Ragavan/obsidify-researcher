---
type: concept
aliases: [transaction cost, trading costs, bid-ask spread cost, net-of-spread, spread crossing, fees, net edge]
tags: [concept, evaluation]
---
# Transaction Costs

## Definition
What it costs to act on a forecast: the bid-ask spread paid when crossing it with market orders, exchange fees or rebates, and price impact. A forecast scored "mid-to-mid" ignores all three. A **net-of-spread** target instead measures what a taker would actually earn, e.g. buy at the ask now and sell at the bid h seconds later.

## Why it matters for LOB / transfer learning
Short-horizon LOB signals are small compared with the spread, so a model can look good on accuracy or rank IC and still lose money. For transfer, the economic edge can disappear on a new asset or period long before statistical skill does, so a transfer result should be reported on both kinds of target. Spread and fee levels also differ by venue and asset (tick size), which is itself a domain shift for any cost-aware model.

## Papers
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: backtests 15 models with no fees and no spread costs; only LSTR and NFLX are profitable.
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: all trading results are gross mid-to-mid markouts before fees.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: makes net-of-spread edge a training target (long: bid(t+h) − ask(t); short: bid(t) − ask(t+h)) and the main score. Edge on Binance coins falls from +1,015 bps (2 months out) to +129 bps (4–6 months out); with +1 bps extra cost, Base keeps +48 bps. The author notes retail taker fees (≥ 2–4 bps) exceed the sub-minute edge.

## Related concepts
[[Backtesting]] · [[Price Impact]] · [[Mid-Price Labelling]] · [[Queue Position]] · [[Non-Stationarity]]
