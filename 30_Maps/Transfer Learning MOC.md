---
type: map
tags: [map]
---
# Transfer Learning MOC

## Core concepts
- [[Transfer Learning]]
- [[Domain Adaptation]]
- [[Pre-training and Fine-tuning]]
- [[Self-Supervised Learning]]
- [[Universal Model]]
- [[Feature Normalisation]] (per-asset scaling as the simplest adaptation)
- [[Order Flow Imbalance]] (depth-scaled, a candidate stock-invariant feature)
- [[Parameter-Efficient Fine-tuning]] (frozen backbone + small adapter)
- [[Catastrophic Forgetting]] (source drift after adaptation)
- [[RelaLOB]] (spread-relative inputs: cross-stock invariance by construction)
- [[TickSSM]] (small pre-trained order-flow foundation model; public weights)
- [[LOBRE]] (frozen self-supervised Level-3 message encoder; AAF objective)
- [[HERMES]] (pre-trained intraday foundation model on minute bars; scale-free window + context token)
- [[Time-Series Foundation Model]] (generic zero-shot forecasters: Chronos, TimesFM, Kronos)
- [[DAgger]] (training on the model's own rollouts: self-induced distribution shift)
- [[Test-Time Adaptation]] (unsupervised weight updates on the target stream; test-time training)
- [[LOB Tokenization]] (the vocabulary a pre-trained LOB model reuses on new assets)

## Transfer settings in LOB research
- Cross-asset (stock → stock)
- Cross-market / cross-exchange
- Cross-regime (calm → volatile, year → year)
- Cross-asset-class (equities ↔ futures ↔ crypto)
- New task on a pre-trained model (e.g. new actions in a simulator)
- Low-label adaptation (frozen encoder + small head on 1–15 days of labels)
- Generic → domain (off-the-shelf time-series foundation model vs market-specific pre-training)
- Data tier (Level-3 labels → Level-2 deployment; event-by-event → conflated snapshots)
- Within-session drift (adapt weights online vs condition on the day's history)

## Papers
<!-- Agent adds papers here, grouped by transfer setting -->
### Cross-asset
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: Sirignano & Cont (2019). Pooled model beats stock-specific models on 25/25 unseen stocks (+1.45% accuracy). Zero-shot, no fine-tuning.
- 📚 [[2026-12-02_zhang_deeplob]]: Zhang, Zohren & Roberts (2019). DeepLOB trained on 5 LSE stocks, tested on 5 unseen ones: accuracy drops by 1.55 / 0.49 / 0.06 points at k = 20 / 50 / 100. No target-trained baseline.
- 📚 [[2026-12-06_cont_price-impact-of-order-book-events]]: Cont, Kukanov & Stoikov (2014). A linear precursor: the same OFI → price relation holds across 50 US stocks with slope ≈ c / depth (λ̂ = 0.98), but it is fitted per stock and ĉ varies. A shared form, not a shared parameter. Pooled zero-shot use never tested.
- 🆕 [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: Zhang, Fang & Yang (2026, secondary sources only). Trained on 10 SSE stocks, tested on 11 non-training stocks: spread-relative inputs beat z-scores by ΔNLL −0.0352 on unseen stocks vs −0.0176 on new dates of seen stocks. The first held-out-stock normalisation ablation in the brain. On Nasdaq, CSCO/INTC → PCLN/TSLA it falls behind comparators.
- 🆕 [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: Firoozye & Treleaven (2026). Execution, not prediction: [[Queue Position]] estimation on Level-2 feeds, trained with Level-3 labels. **One source → many targets:** an AAPL-trained 16-unit MLP, applied unchanged to 71 Nasdaq stocks, beats per-stock models (median error 3.47% vs 3.64%, 50/71 stocks) and a pooled own model (3.91%), in every tick regime; large-tick books stay hardest (4.61% vs 1.63% small-tick).
- 🆕 [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: Pandey (2026). [[TickSSM]] 4 trained pooled on 3 [[Binance Futures]] coins (BTC, ETH, SOL; L2 depth + trades), tested on later months that include unseen DOGE/XRP (2 months out) and SUI/AVAX (4–6 months out). Volatility rank IC .81–.89 throughout; net-of-spread edge +1,015 → +129 bps (Base) while every baseline turns negative. A bounded recurrent state is the stated reason it stays stable on unseen coins (peak state 9.63 → 0.96). Seen and unseen coins pooled in the headline tables.

### Cross-market (by retraining: does the recipe transfer?)
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). 15 architectures retrained on Nasdaq 2021/2022 after FI-2010. FI-2010 rankings don't carry over: the F1 spread shrinks from ≈ 40 to ≈ 8 points and the top model loses ≈ 20 points. No weights are transferred.

### Pre-training (proposed, not yet tested in the brain)
- 📚 [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: Wallbridge (2020). A from-scratch LOB Transformer that overfits FI-2010 and is sensitive to initialisation. The paper argues models "should implement self-supervision as pretraining". No transfer test: the "before" picture for a pre-training chapter. (Tested in 2026 by [[2026-12-21_linna_lobre-transferable-lob-representations|LOBRE]]: pre-trained beats from-scratch on every asset.)

### Pre-train → adapt (frozen backbone vs full update)
- 🆕 [[2026-12-15_sun_passive-action-residual-flow-matching]]: Sun, Ren & Cao (2026, abstract only). A pre-trained flow-matching LOB simulator adapted to 4 unseen market-order sizes in [[ABIDES]]. Adapter-only: MAE 0.4788, zero drift on no-action behaviour; full update of a joint model: MAE 0.4707, drift 0.3236. Reports target gain *and* source drift.

### Cross-asset-class (pre-train once → zero-shot / frozen probe)
- 🆕 [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: Pandey (2026). [[TickSSM]] 3 (3.54M) pre-trained self-supervised on trades from crypto futures, Nasdaq equities, FX and gold. Zero-shot 60 s volatility RankIC +0.809 on an unseen coin (60 days) and best on Polymarket (+0.418 vs LightGBM +0.350), but venue-fitted LightGBM/HAR lead on FX, gold and 2012 Nasdaq. Volatility transfers; return direction hardly does (≤ 0.07). Trades only, single seed.
- 🆕 [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: equities → index futures with no retraining. The AAPL logistic queue-position model (Aug 2026) gets 5.2% error on CME E-mini S&P 500 futures (one day, Mar 2025), the same as an ES-trained MLP (pessimistic rule 8.2%). Also crosses venue, data vendor and year. Execution task.

### Pre-train → frozen encoder (held-out assets, low labels)
- 🆕 [[2026-12-21_linna_lobre-transferable-lob-representations]]: Linna, Baltakys & Kanniainen (2026, abstract only). [[LOBRE]]: a transformer pre-trained label-free on Nasdaq Level-3 messages of 6 assets, frozen, with a small head on 1 or 15 days of labels. +0.049 Macro-F1 over the same transformer from scratch across 12 assets (6 held out; every asset improves, most with 1 day of labels) and +0.049 on 6 more assets from other sectors six months later. Ties GBDT on 28 hand-crafted features. Masked modelling alone gives no usable frozen representation; forecasting future order-flow aggregates (AAF) does (+0.055).

### Pre-train → probe / fine-tune / reuse head (market data, not LOB)
- 🆕 [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: Iosifidis (2026). [[HERMES]]: a 2.4M-parameter Transformer pre-trained on 22.5 years of US one-minute bars (1,971 tickers) with multi-horizon quantile targets. Next-hour volatility QLIKE: fine-tuned 0.1330, frozen linear probe 0.1333, same network from scratch 0.1356, GRU 0.1354. Only +1.9% over from scratch, but beats generic [[Time-Series Foundation Model|time-series foundation models]] zero-shot by +7.5% to +84.8%. With 10k labels, reusing the pre-trained forecast head beats fine-tuning. Bars only, US only.

### Cross-feed-granularity (event-by-event → snapshots)
- 🆕 [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: the event-trained AAPL queue-position model's median error across 71 stocks rises from 2.58% (every event) to 7.83% / 10.18% / 13.29% on 1 / 10 / 100 ms conflated snapshots; retraining on conflated data helps mainly on deep, large-tick books (BAC). The brain's first measured sampling-cadence shift.

### Cross-regime / cross-time
- 🆕 [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: the clearest decay curve in the brain. Same model, same venue, 2 vs 4–6 months after training: 60 s return rank IC .17 → .04, net edge +1,015 → +129 bps, volatility rank IC .81 → .89. Economic skill decays far faster than volatility skill.
- 🆕 [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: Shadbolt, Hansen & Kanniainen (2026, abstract only). Intraday drift, two answers compared: **conditioning** (an LSTM that carries its state through the trading day) beats **online adaptation** (four [[Test-Time Adaptation|test-time-training]] memories: 7–25× slower, worse calibrated than every baseline, 0.046–0.072 macro-F1 behind) on LOBSTER AAPL/TSLA/NVDA. Event-time horizons only; no cross-asset test.
- 🆕 [[2026-12-21_linna_lobre-transferable-lob-representations]]: a frozen pre-trained encoder keeps its +0.049 Macro-F1 lead on 6 additional assets from other sectors tested six months later (abstract only).
- 🆕 [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: pre-training ends Dec 2023, testing runs Jul 2025 – Nov 2026; the model still beats all baselines, but decay across the 17 test months isn't measured (one pooled average).
- 📚 [[2026-12-06_cont_price-impact-of-order-book-events]]: intraday regime shift. Price impact is ~5× higher at the open than at the close, and conditioning on depth explains it: adaptation by an observable covariate.
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). FI-2010's anchored folds test each model on the next unseen day, but within 10 days of one month: a cross-time test in name only. No cross-stock test.
- 📚 [[2026-12-01_sirignano_universal-features-of-price-formation]]: same model stays accurate on Jan–Mar 2017 without recalibration (trained Jan 2014 – May 2015).

Back to [[_Index]]
