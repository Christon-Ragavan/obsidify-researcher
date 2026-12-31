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
- [[Probabilistic Forecasting]]
- [[Realized Volatility]]
- [[Level-3 Order Book Data]]
- [[Queue Position]] (execution-side; volume ahead of a resting order)
- [[LOB Tokenization]] (how events become tokens: joint vocabulary vs factored fields)
- [[Test-Time Adaptation]] (weights updated online on the test stream)
- [[Transaction Costs]] (spread crossing and fees; net-of-spread targets)

## Models
- [[LSTM]]
- [[Universal Model]]
- [[DeepLOB]]
- [[Convolutional Neural Network]]
- [[Attention Mechanism]]
- [[TransLOB]]
- [[Flow Matching]] (generative)
- [[RelaLOB]]
- [[State Space Model]]
- [[TickSSM]]
- [[LOBRE]]
- [[HERMES]] (bars, not LOB)
- [[Time-Series Foundation Model]]
- [[DAgger]] (training method for models fed their own outputs)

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
- 🆕 [[2026-12-21_linna_lobre-transferable-lob-representations]]: Linna, Baltakys & Kanniainen (2026, abstract only). [[LOBRE]]: a transformer encoder over raw Nasdaq Level-3 messages (one token per message), pre-trained label-free (future order-flow aggregates + masked messages) and used frozen with a small head. Beats the same transformer from scratch on 12/12 assets (+0.049 Macro-F1 on average) on four unnamed short-horizon tasks; ties GBDT and logistic regression on 28 hand-crafted features.

### Event-level inputs & session memory (tokenizers, LSTM state, test-time training)
- 🆕 [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: Shadbolt, Hansen & Kanniainen (2026, abstract only). Two controlled studies on 94 days of [[LOBSTER]] AAPL/TSLA/NVDA mid-price direction. RISTO, a factored [[LOB Tokenization|tokenizer]] (per-field embeddings + continuous residuals), is the best-calibrated input under both an LSTM and a Transformer (vs LOBERT-style and DeepLOB-style raw inputs). An [[LSTM]] that keeps its state through the trading day beats the stateless one everywhere at ≈ 1% extra latency; four [[Test-Time Adaptation|test-time-training]] memories are 7–25× slower and 0.046–0.072 macro-F1 behind.

### Probabilistic forecasting & scale-invariant inputs
- 🆕 [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: Zhang, Fang & Yang (2026, secondary sources only). [[RelaLOB]]: spread-relative book coordinates + window attention + a bid-ask branch, three-state probabilities scored by NLL. Best NLL on SSE (0.8447 vs SimLOB 0.8531); skill is mostly in predicting *whether* the mid moves, not *which way*. An OFI–QI logit is competitive on large-tick Nasdaq stocks.

### State-space models (trades, order flow, L2 depth)
- 🆕 [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: Pandey (2026). [[TickSSM]] 3: 6 continuous-time selective [[State Space Model|SSM]] blocks over raw trades, one nested head for volatility, count, return, OFI and jumps at 5 s – 15 min, plus a frozen-backbone online adapter. Beats its v2 on 19/20 targets; LightGBM on 20 engineered features still leads short-horizon volatility. No book depth.
- 🆕 [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: Pandey (2026). [[TickSSM]] 4 (Nano 179K / Micro 389K / Base 1.43M): adds 10-level L2 depth + book deltas through a scale-free conv encoder, bounded oscillatory SSM blocks (real + damped rotating modes, tanh drive), a GRU, a HAR-anchored volatility head and a net-of-spread long/short edge head. Binance perpetuals, Jun 2025: Base +1,015 bps net vs DeepLOB-GRU +782 and LightGBM-L2 +671; volatility rank IC ≈ .82 for all L2 models including HAR. Trained from scratch; INT8 versions lose little.

### Market foundation models on bars (no order book; for the pre-training recipe)
- 🆕 [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: Iosifidis (2026). [[HERMES]]: encoder-only Transformer over a scale-free window of 30–120 one-minute bars plus a daily context token, pre-trained to forecast quantiles of high, low, close, volume and realised volatility at 5–60 min. Beats GRU, LSTM, HAR and bar-fed [[DeepLOB]] / TABL by ≈ 2% on next-hour volatility and volume; 3 layers ≈ 12 layers.

### Execution-side estimation (queue position; not price prediction)
- 🆕 [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: Firoozye & Treleaven (2026). An O(1) online estimator tracks volume ahead of a resting order on Level-2 feeds; a learned probability that each cancel came from ahead (11 relative features, 16-unit MLP, [[DAgger]] with Level-3 labels) replaces fixed rules. AAPL: 7.2% (pessimistic) → 2.8%; 71 stocks: 6.57% → 2.98% median; 307 ns per call. Size match against recent adds is the main signal.

### Generative models & simulators
- 🆕 [[2026-12-15_sun_passive-action-residual-flow-matching]]: Sun, Ren & Cao (2026, abstract only). PAR-FM: a [[Flow Matching]] LOB simulator with a frozen passive (no-action) generator and a gated action residual, adapted to unseen market-order sizes. Simulation, not forecasting.

### Benchmarks & reproductions (many architectures)
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). [[LOBCAST]] re-runs 15 deep models (MLP to attention models). FI-2010 F1 41–83; on new Nasdaq data all fall to ≈ 48–61. Five of the six best FI-2010 models use [[Attention Mechanism|attention]].

Back to [[_Index]]
