---
type: concept
aliases: [test-time training, TTT, TTA, test-time adaptation, online adaptation, test-time-training memory, online learning at test time]
tags: [concept, method]
---
# Test-Time Adaptation

## Definition
Updating a model *while it is being used* on the target data, usually with a self-supervised loss computed on the incoming test stream (no labels needed). **Test-time training (TTT)** layers or memories build this into the architecture: their weights act as a memory that is trained online as each new sequence arrives. It contrasts with conditioning on context (a recurrent state or a context token), where the weights stay fixed.

## Why it matters for LOB / transfer learning
It's the unsupervised end of [[Domain Adaptation]]: the model adjusts to a new stock, venue or regime from the target's own data, without a labelled fine-tuning set. For LOBs it's a natural fit for intraday [[Non-Stationarity]], but it adds latency and can chase noise on low signal-to-noise targets. The cheaper alternatives in the brain are stateful memory, output-only recalibration and frozen encoders.

## Papers
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: four TTT memories on LOBSTER AAPL/TSLA/NVDA mid-price direction are 7–25× slower than a stateful LSTM, worse calibrated than every baseline and 0.046–0.072 macro-F1 behind it. Carrying the LSTM state through the day wins. Whether TTT helps at wall-clock horizons is left open (abstract only).
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: a lighter cousin: the backbone stays frozen and an online adapter only rescales and shifts outputs once realised targets arrive (supervised, delayed), lifting 15 s volatility correlation.

## Related concepts
[[Domain Adaptation]] · [[Non-Stationarity]] · [[LSTM]] · [[Parameter-Efficient Fine-tuning]] · [[Catastrophic Forgetting]] · [[Probabilistic Forecasting]] · [[TickSSM]]
