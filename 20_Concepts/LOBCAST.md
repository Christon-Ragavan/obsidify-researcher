---
type: concept
aliases: [LOBCAST framework, LOB-2021, LOB-2022]
tags: [concept, benchmark, tool]
---
# LOBCAST

## Definition
An open-source PyTorch Lightning framework for LOB-based stock trend prediction (Prata et al., 2024): data preprocessing for [[FI-2010]] and [[LOBSTER]], 15 re-implemented deep models (incl. [[DeepLOB]]), two ensembles, hyperparameter search, F1-based evaluation and a [[Backtesting|backtest]]. Code: https://github.com/matteoprata/LOBCAST.
It also defines two LOBSTER datasets, LOB-2021 (1–15 July 2021) and LOB-2022 (1–15 Feb 2022), on six Nasdaq stocks (SOFI, NFLX, CSCO, WING, SHLS, LSTR). These are not released, but the recipe is described.

## Why it matters for LOB / transfer learning
It is the closest thing to a shared experimental harness in the field. Its main finding, that FI-2010 rankings don't survive on new data, is a model-selection transfer result. Its own splits pool all stocks, so leave-one-stock-out and cross-period (2021 → 2022) splits would be natural extensions for transfer experiments.

## Papers
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: introduces it. 15 models reach F1 ≈ 41–83 on FI-2010 but only ≈ 48–61 on LOB-2021/2022.
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: [[TransLOB]]'s original paper reports FI-2010 F1 up to 91.6; LOBCAST's re-run gets 59.4 ± 2.6, one of the largest reproduction gaps of the 15 models.

## Related concepts
[[TransLOB]] · [[FI-2010]] · [[LOBSTER]] · [[DeepLOB]] · [[Backtesting]] · [[Mid-Price Labelling]] · [[Walk-Forward Validation]]
