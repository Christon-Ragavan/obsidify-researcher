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
- [[Order Flow Imbalance]]
- [[Price Impact]]
- [[LOB Simulation]]

## Models
- [[LSTM]]
- [[Universal Model]]
- [[DeepLOB]]
- [[Convolutional Neural Network]]
- [[Attention Mechanism]]
- [[TransLOB]]
- [[Flow Matching]] (generative)

## Papers
<!-- Agent adds papers here, grouped by approach (CNN/LSTM, transformers, ...) -->
### Order flow & price impact (linear, explanatory)
- 📚 [[2026-12-06_cont_price-impact-of-order-book-events]]: Cont, Kukanov & Stoikov (2014). [[Order Flow Imbalance]] at the best quotes explains 65% of 10-second mid-price changes across 50 US stocks (trade imbalance: 32%), with slope ≈ c / depth. Contemporaneous, not a forecast: the one-parameter baseline deep models should beat.

### Linear & kernel baselines (hand-crafted features)
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). Ridge regression and an RBF network on 144 hand-crafted features; the original [[FI-2010]] baselines (F1 ≈ 0.41–0.46 at best).

### Recurrent (LSTM)
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: Sirignano & Cont (2019). Universal pooled LSTM on ~500 Nasdaq stocks; next-price-change direction.

### Convolutional + recurrent (CNN-LSTM)
- 📚 [[2026-12-02_zhang_deeplob]]: Zhang, Zohren & Roberts (2019). DeepLOB: CNN + Inception + LSTM on raw 10-level snapshots; state of the art on FI-2010, stable on a year of LSE data, transfers to 5 unseen stocks.
### Transformers
- 📚 [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: Wallbridge (2020). [[TransLOB]]: dilated causal convolutions + a 2-block causal Transformer on raw FI-2010 snapshots. Reports F1 88.7 / 80.7 / 88.2 at k = 10 / 20 / 50 (vs DeepLOB 83.4 / 72.8 / 80.4), but [[LOBCAST]] reproduces only 59.4. Calls for self-supervised pre-training.

### Generative models & simulators
- 🆕 [[2026-12-15_sun_passive-action-residual-flow-matching]]: Sun, Ren & Cao (2026, abstract only). PAR-FM: a [[Flow Matching]] LOB simulator with a frozen passive (no-action) generator and a gated action residual, adapted to unseen market-order sizes. Simulation, not forecasting.

### Benchmarks & reproductions (many architectures)
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). [[LOBCAST]] re-runs 15 deep models (MLP to attention models). FI-2010 F1 41–83; on new Nasdaq data all fall to ≈ 48–61. Five of the six best FI-2010 models use [[Attention Mechanism|attention]].

Back to [[_Index]]
