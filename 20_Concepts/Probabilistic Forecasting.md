---
type: concept
aliases: [probabilistic forecast, calibration, calibrated probabilities, NLL, negative log-likelihood, Brier score, proper scoring rule, reliability diagram]
tags: [concept, method]
---
# Probabilistic Forecasting

## Definition
Predicting a full probability distribution over outcomes (e.g. P(down), P(stationary), P(up)) rather than a single class, and judging it with proper scoring rules such as negative log-likelihood (NLL) or the Brier score. **Calibration** means the predicted probabilities match observed frequencies (events forecast at 30% happen about 30% of the time), usually checked with reliability diagrams.

## Why it matters for LOB / transfer learning
Most LOB papers report accuracy or F1, which hide whether the model's confidence is right. Under domain shift (a new stock, venue or regime) a classifier can keep its accuracy but become badly over- or under-confident, and that matters for position sizing and risk. Reporting NLL and calibration on held-out stocks makes transfer gaps visible in a way F1 can't, and NLL is less sensitive to the class-balance problems of [[Mid-Price Labelling]].

## Papers
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: three-state mid-price probabilities scored by NLL and Brier, with CORP reliability and Murphy-diagram diagnostics; reports NLL separately for out-of-sample dates and non-training stocks (0.84 vs 0.94 on SSE, per a secondary summary).
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: pre-trains on 0.1 / 0.5 / 0.9 quantiles of five path functionals at four horizons with a pinball loss; downstream point forecasts scored by QLIKE and MAE (calibration of the quantiles not reported).
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: reports expected calibration error (ECE) alongside macro-F1 and discrimination by confidence. The factored RISTO tokenizer is the best-calibrated input under both an LSTM and a Transformer; test-time-training memories are worse calibrated than every baseline (abstract only).

## Related concepts
[[Mid-Price Prediction]] · [[Mid-Price Labelling]] · [[RelaLOB]] · [[Non-Stationarity]] · [[Domain Adaptation]] · [[HERMES]] · [[LOB Tokenization]] · [[Test-Time Adaptation]]
