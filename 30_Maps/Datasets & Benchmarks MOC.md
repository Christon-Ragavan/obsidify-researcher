---
type: map
tags: [map]
---
# Datasets & Benchmarks MOC

## Datasets
- [[FI-2010]]
- [[LOBSTER]]
- LOB-2021 / LOB-2022 (Nasdaq via LOBSTER, defined in [[LOBCAST]], not released)
- [[London Stock Exchange]] (proprietary)

## Venues
- [[Nasdaq Nordic]] (source of FI-2010)
- [[London Stock Exchange]]
- US Nasdaq via [[LOBSTER]]

## Protocol concepts
- [[Walk-Forward Validation]]
- [[Feature Normalisation]]
- [[Mid-Price Labelling]]
- [[Handcrafted LOB Features]]
- [[Backtesting]]

## Benchmarks
<!-- Agent adds benchmark studies here -->
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). Introduces [[FI-2010]]: 5 Helsinki stocks, 10 days, 144 features, 3-class labels (threshold 0.002, k = 1–10), day-based anchored folds. Baseline F1 ≈ 0.41–0.46 at best. No held-out-stock split.
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). [[LOBCAST]] framework: 15 deep models re-run on FI-2010 (best F1 82.6) and retrained on LOB-2021/2022 (6 Nasdaq stocks, all models ≈ 48–61 F1). Stocks pooled, no held-out-stock split.
- [[FI-2010]] Setup 1 (9 anchored day-folds) and Setup 2 (train days 1–7, test 8–10): the protocols [[DeepLOB]] reports on. Label definition: see [[Mid-Price Labelling]].

## Papers by dataset
<!-- Agent lists which papers evaluate on which data, which shows where transfer has and hasn't been tested -->
| Paper | Data | Assets | Period | Transfer tested |
|---|---|---|---|---|
| [[2026-12-01_sirignano_universal-features-of-price-formation\|Sirignano & Cont 2019]] | [[LOBSTER]] (Nasdaq L3) | ~1,000 US stocks | 2014–2017 | cross-stock (unseen stocks), cross-time |
| [[2026-12-02_zhang_deeplob\|Zhang et al. 2019 (DeepLOB)]] | [[FI-2010]] · [[London Stock Exchange]] | 5 Nordic stocks · 10 FTSE stocks | 2010 (10 days) · 2017 | cross-stock on LSE (5 → 5 unseen), same period |
| [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting\|Ntakaris et al. 2018 (FI-2010)]] | [[FI-2010]] ([[Nasdaq Nordic]]) | 5 Helsinki stocks | 1–14 June 2010 | next-day only (anchored folds); no cross-stock |
| [[2026-12-04_prata_lob-based-deep-learning-benchmark\|Prata et al. 2024 (LOBCAST)]] | [[FI-2010]] · [[LOBSTER]] (LOB-2021, LOB-2022) | 5 Nordic · 6 Nasdaq stocks (pooled) | 2010 · Jul 2021 · Feb 2022 | cross-dataset by retraining (architecture ranking, not weights); no cross-stock, no 2021 → 2022 test |
| [[2026-12-05_wallbridge_transformers-for-limit-order-books\|Wallbridge 2020 (TransLOB)]] | [[FI-2010]] ([[Nasdaq Nordic]]) | 5 Helsinki stocks (pooled) | June 2010 (train days 1–7, test 8–10) | none (in-domain only; generalisation left to future work) |

Back to [[_Index]]
