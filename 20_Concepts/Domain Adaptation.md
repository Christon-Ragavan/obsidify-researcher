---
type: concept
aliases: [DA]
tags: [concept]
---
# Domain Adaptation

## Definition
A form of transfer learning where the task stays the same but the data distribution differs between source and target domains.

## Why it matters for LOB / transfer learning
Different stocks, exchanges and periods are different domains of the same prediction task, so LOB transfer is often a domain adaptation problem.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: shows plain pooling across stocks works without any adaptation. Normalisation and grouping by sector or tick size didn't help, so this is the baseline a DA method must beat.
- [[2026-12-02_zhang_deeplob]]: z-scores each stock's inputs with its own previous 5 days, a simple implicit adaptation step that puts all stocks on one scale. Not ablated, so its share of the transfer result is unknown.

## Related concepts
[[Transfer Learning]] · [[Non-Stationarity]]
