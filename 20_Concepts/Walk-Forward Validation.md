---
type: concept
aliases: [anchored cross-validation, anchored forward cross-validation, walk-forward, rolling-origin evaluation, expanding-window validation, day-forward split]
tags: [concept, protocol]
---
# Walk-Forward Validation

## Definition
An evaluation protocol for time series: train on data up to time t, test on the period right after t, then move t forward and repeat. "Anchored" (expanding-window) means the training set always starts at the beginning and grows; "rolling" means it keeps a fixed length. It never tests on data that comes before the training data.

## Why it matters for LOB / transfer learning
It's the honest default for financial data, and each fold is a small cross-time transfer test. But when the whole dataset spans only days, walk-forward only checks the next day, not a new regime. It also says nothing about unseen assets unless combined with a held-out-asset split.

## Papers
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: defines the [[FI-2010]] protocol: day-based anchored folds, training grows by one day up to 9 days, each fold tests on the next day.
- [[2026-12-02_zhang_deeplob]]: reports FI-2010 "Setup 1" (these anchored folds) and "Setup 2" (train days 1–7, test 8–10); notes that early folds give deep models little training data.
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: tests a fixed model on months well after training (a long-gap forward test rather than rolling folds).
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: one fixed split per dataset (FI-2010 days 1–7 / 8–10; LOBSTER 6 / 2 / 2 trading days train / val / test per stock), not rolling folds.

## Related concepts
[[Non-Stationarity]] · [[FI-2010]] · [[Mid-Price Prediction]]
