---
type: concept
aliases: [realised volatility, RV, realized variance, HAR, volatility forecasting]
tags: [concept]
---
# Realized Volatility

## Definition
Volatility measured from high-frequency returns over a window, usually the square root of the sum of squared intraday returns. A standard forecasting target in microstructure, with the HAR model (a linear regression on daily, weekly and monthly RV) as the classic baseline. Forecasts are often scored by correlation or rank correlation (RankIC) with realised values, or by the QLIKE loss.

## Why it matters for LOB / transfer learning
Volatility is a scale-free, label-free target defined on every asset, and it seems to transfer across assets and venues much better than price direction does. That makes it a useful pre-training or auxiliary target, and a reason to report activity/volatility and direction results separately in transfer experiments.

## Papers
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: forecasts RV at 5 s – 15 min as one of five targets. Zero-shot 60 s RV RankIC ranges from +0.168 (2012 Nasdaq) to +0.809 (unseen coin SUIUSDT), while zero-shot return correlations stay ≤ 0.07. HAR and LightGBM remain strong baselines.
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: next-60-minute and rest-of-day RV forecasting on US stocks, scored by QLIKE against two HAR-type baselines. Fine-tuned [[HERMES]] 0.1330 vs HAR 0.1450 and GRU 0.1354; RV is also one of its five pre-training targets.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: 60 s volatility is one of six targets, anchored to a HAR forecast (log-offset, cumulative max across horizons). VolIC stays at .81–.89 for every L2 model, HAR included, on seen and unseen coins 2 and 4–6 months out, so volatility is the easy part. On a 60-day unseen coin (SUIUSDT), the trades-only Base gets pooled VolIC .816 and QLIKE .346 vs HAR .662 / .427.

## Related concepts
[[TickSSM]] · [[Probabilistic Forecasting]] · [[Mid-Price Prediction]] · [[Non-Stationarity]] · [[Order Flow Imbalance]] · [[HERMES]]
