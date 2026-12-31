---
type: concept
aliases: [distribution shift, regime change]
tags: [concept]
---
# Non-Stationarity

## Definition
Statistical properties of the data change over time. In markets this comes from regimes, volatility changes, tick-size changes and market structure changes.

## Why it matters for LOB / transfer learning
It's the main reason LOB models degrade over time. In effect, transferring across time periods is transfer learning too.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: accuracy stays stable a year or more out of sample, and longer training windows beat shorter ones. The authors note this does not mean the data itself is stationary.
- [[2026-12-02_zhang_deeplob]]: handles drift by re-normalising inputs with a rolling 5-day window; out-of-sample accuracy on the last 3 months of 2017 is stable day to day.
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: drops auctions to avoid structural breaks and tests each fold on the next unseen day ([[Walk-Forward Validation]]), but the whole dataset spans only 10 days, so it can't show regime shift.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: compares a calm (July 2021) and a volatile (Feb 2022) period on the same 6 stocks; scores are generally lower in 2022. Each period is trained and tested separately, so no cross-period transfer test. The easiest stock (CSCO) is the one the authors call most stationary.
- [[2026-12-06_cont_price-impact-of-order-book-events]]: intraday seasonality. Price impact is ~5× higher at the open than at the close and ~2× its average near the open, and depth explains the pattern, so the shift can be corrected by conditioning on an observable.
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: handles intraday drift by online output recalibration (frozen model, updates only after each horizon has elapsed, capped step size) instead of daily refitting. Over 60 days on an unseen coin, the never-refitted zero-shot model beats daily-refitted LightGBM on 38/60 days for 60 s volatility.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: a frozen pre-trained encoder keeps its +0.049 Macro-F1 advantage over from-scratch on 6 additional assets from other sectors tested six months later (abstract only).
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: an equity model (AAPL, Aug 2026) applied to CME E-mini futures from Mar 2025 keeps its accuracy (5.2%, same as an ES-trained model): cross-year and cross-asset-class in one step. A shift in feed granularity (event-by-event → 100 ms snapshots) hurts far more (median error 2.58% → 13.29%).
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: two answers to intraday drift compared head to head. Conditioning on the day (a stateful LSTM) beats adapting weights online (four test-time-training memories: 7–25× slower, 0.046–0.072 macro-F1 behind, worse calibrated). Event-time horizons only (abstract only).
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: a cross-time decay curve inside one venue. Base's 60 s RetIC falls from .17 (Jun 2025) to .04 (Aug/Oct 2025) and its net-of-spread edge from +1,015 to +129 bps, while VolIC rises (.81 → .89). Every baseline turns negative in the later period.

## Related concepts
[[Domain Adaptation]] · [[Mid-Price Prediction]] · [[Walk-Forward Validation]] · [[Feature Normalisation]] · [[Price Impact]] · [[Realized Volatility]] · [[LOBRE]] · [[Queue Position]] · [[Test-Time Adaptation]]
