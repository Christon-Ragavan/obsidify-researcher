---
type: map
tags: [map]
---
# Transfer Learning MOC

## Core concepts
- [[Transfer Learning]]
- [[Domain Adaptation]]
- [[Pre-training and Fine-tuning]]
- [[Universal Model]]
- [[Feature Normalisation]] (per-asset scaling as the simplest adaptation)

## Transfer settings in LOB research
- Cross-asset (stock → stock)
- Cross-market / cross-exchange
- Cross-regime (calm → volatile, year → year)
- Cross-asset-class (equities ↔ futures ↔ crypto)

## Papers
<!-- Agent adds papers here, grouped by transfer setting -->
### Cross-asset
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: Sirignano & Cont (2019). Pooled model beats stock-specific models on 25/25 unseen stocks (+1.45% accuracy). Zero-shot, no fine-tuning.
- 📚 [[2026-12-02_zhang_deeplob]]: Zhang, Zohren & Roberts (2019). DeepLOB trained on 5 LSE stocks, tested on 5 unseen ones: accuracy drops by 1.55 / 0.49 / 0.06 points at k = 20 / 50 / 100. No target-trained baseline.

### Cross-regime / cross-time
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). FI-2010's anchored folds test each model on the next unseen day, but within 10 days of one month: a cross-time test in name only. No cross-stock test.
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: same model stays accurate on Jan–Mar 2017 without recalibration (trained Jan 2014 – May 2015).

Back to [[_Index]]
