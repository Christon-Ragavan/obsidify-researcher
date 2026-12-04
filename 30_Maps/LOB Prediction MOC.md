---
type: map
tags: [map]
---
# LOB Prediction MOC

## Core concepts
- [[Limit Order Book]]
- [[Mid-Price Prediction]]
- [[Non-Stationarity]]
- [[Long Memory]]
- [[Mid-Price Labelling]]
- [[Handcrafted LOB Features]]
- [[Feature Normalisation]]
- [[Backtesting]]

## Models
- [[LSTM]]
- [[Universal Model]]
- [[DeepLOB]]
- [[Convolutional Neural Network]]
- [[Attention Mechanism]]

## Papers
<!-- Agent adds papers here, grouped by approach (CNN/LSTM, transformers, ...) -->
### Linear & kernel baselines (hand-crafted features)
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). Ridge regression and an RBF network on 144 hand-crafted features; the original [[FI-2010]] baselines (F1 ≈ 0.41–0.46 at best).

### Recurrent (LSTM)
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: Sirignano & Cont (2019). Universal pooled LSTM on ~500 Nasdaq stocks; next-price-change direction.

### Convolutional + recurrent (CNN-LSTM)
- 📚 [[2026-12-02_zhang_deeplob]]: Zhang, Zohren & Roberts (2019). DeepLOB: CNN + Inception + LSTM on raw 10-level snapshots; state of the art on FI-2010, stable on a year of LSE data, transfers to 5 unseen stocks.
### Benchmarks & reproductions (many architectures)
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). [[LOBCAST]] re-runs 15 deep models (MLP to attention models). FI-2010 F1 41–83; on new Nasdaq data all fall to ≈ 48–61. Five of the six best FI-2010 models use [[Attention Mechanism|attention]].

Back to [[_Index]]
