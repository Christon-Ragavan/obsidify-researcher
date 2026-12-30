---
type: concept
aliases: [mid-price forecasting, price movement prediction]
tags: [concept]
---
# Mid-Price Prediction

## Definition
Forecasting how the mid-price (the average of the best bid and best ask) will move over a short horizon. It's usually framed as up / stationary / down classification.

## Why it matters for LOB / transfer learning
The standard task in LOB deep learning. Results depend heavily on label definition, horizon and threshold, so compare these carefully across papers before drawing conclusions about transfer.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: predicts the direction of the next mid-price change in event time (binary, ±1), not a fixed-horizon three-class label.
- [[2026-12-02_zhang_deeplob]]: three-class (up / stationary / down) on smoothed mid-prices, horizons k = 10–100 events. See [[Mid-Price Labelling]].
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: sets up the task as a public benchmark ([[FI-2010]]): 3 classes, F1 as the headline metric because the stationary class dominates at short horizons.
- [[2026-12-06_cont_price-impact-of-order-book-events]]: not a forecast. Concurrent [[Order Flow Imbalance]] explains 65% of 10-second mid-price changes, which suggests that predicting the mid-price is largely predicting the next interval's order flow.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: probabilistic three-state forecasting scored by NLL and calibration, not F1 alone. Finds most of the skill is in predicting *whether* the mid moves (activity), not *which way*.
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: event-level mid-price direction on LOBSTER AAPL/TSLA/NVDA, judged on discrimination, discrimination by confidence, calibration and latency. A secondary summary puts macro-F1 at ≈ 0.49 (stateful LSTM), so gains between inputs and memories are small (abstract only).

## Related concepts
[[Limit Order Book]] · [[Non-Stationarity]] · [[Mid-Price Labelling]] · [[DeepLOB]] · [[Order Flow Imbalance]] · [[Probabilistic Forecasting]] · [[RelaLOB]] · [[LOB Tokenization]]
