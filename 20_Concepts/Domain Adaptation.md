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
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: not a transfer paper, but shows how large preprocessing effects are: on [[FI-2010]] the same RBF baseline gains ~13 F1 points just from z-score instead of raw inputs. See [[Feature Normalisation]].
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: invariance by construction. Spread-relative inputs remove price level, volume scale and tick size, so source and target stocks look alike before training; the gain is largest on unseen stocks.
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: a negative result for online, unsupervised adaptation: test-time-training memories that update their weights on the test stream lose to a stateful LSTM within the trading day (slower, less accurate, worse calibrated). Whether they help at wall-clock horizons is open (abstract only). See [[Test-Time Adaptation]].

## Related concepts
[[Transfer Learning]] · [[Non-Stationarity]] · [[Feature Normalisation]] · [[RelaLOB]] · [[Test-Time Adaptation]]
