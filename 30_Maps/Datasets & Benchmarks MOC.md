---
type: map
tags: [map]
---
# Datasets & Benchmarks MOC

## Datasets
- [[FI-2010]]
- [[LOBSTER]]
- [[London Stock Exchange]] (proprietary)

## Benchmarks
<!-- Agent adds benchmark studies here -->
- [[FI-2010]] Setup 1 (9 anchored day-folds) and Setup 2 (train days 1–7, test 8–10): the protocols [[DeepLOB]] reports on. Label definition: see [[Mid-Price Labelling]].

## Papers by dataset
<!-- Agent lists which papers evaluate on which data, which shows where transfer has and hasn't been tested -->
| Paper | Data | Assets | Period | Transfer tested |
|---|---|---|---|---|
| [[2026-12-01_sirignano_universal-features-of-price-formation\|Sirignano & Cont 2019]] | [[LOBSTER]] (Nasdaq L3) | ~1,000 US stocks | 2014–2017 | cross-stock (unseen stocks), cross-time |
| [[2026-12-02_zhang_deeplob\|Zhang et al. 2019 (DeepLOB)]] | [[FI-2010]] · [[London Stock Exchange]] | 5 Nordic stocks · 10 FTSE stocks | 2010 (10 days) · 2017 | cross-stock on LSE (5 → 5 unseen), same period |

Back to [[_Index]]
