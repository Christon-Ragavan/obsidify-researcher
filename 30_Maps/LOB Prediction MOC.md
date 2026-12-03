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

## Models
- [[LSTM]]
- [[Universal Model]]
- [[DeepLOB]]
- [[Convolutional Neural Network]]

## Papers
<!-- Agent adds papers here, grouped by approach (CNN/LSTM, transformers, ...) -->
### Linear & kernel baselines (hand-crafted features)
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). Ridge regression and an RBF network on 144 hand-crafted features; the original [[FI-2010]] baselines (F1 ≈ 0.41–0.46 at best).

### Recurrent (LSTM)
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: Sirignano & Cont (2019). Universal pooled LSTM on ~500 Nasdaq stocks; next-price-change direction.

### Convolutional + recurrent (CNN-LSTM)
- 📚 [[2026-12-02_zhang_deeplob]]: Zhang, Zohren & Roberts (2019). DeepLOB: CNN + Inception + LSTM on raw 10-level snapshots; state of the art on FI-2010, stable on a year of LSE data, transfers to 5 unseen stocks.

Back to [[_Index]]
