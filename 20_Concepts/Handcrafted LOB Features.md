---
type: concept
aliases: [hand-crafted features, handcrafted features, engineered LOB features, Kercheval-Zhang features, feature engineering]
tags: [concept]
---
# Handcrafted LOB Features

## Definition
Features designed by hand from the order book instead of learned by a model: spreads, mid-price, differences between levels, mean prices and volumes, accumulated depth differences, time derivatives and event intensities. The best-known set is the one from Kercheval & Zhang (2015), which [[FI-2010]] ships as a 144-dimensional vector.

## Why it matters for LOB / transfer learning
Hand-crafted features encode assumptions about what matters, and some are scale- or tick-size-dependent (e.g. raw price differences), which can hurt transfer across assets. End-to-end models like [[DeepLOB]] replace them with learned features from raw levels. Whether learned or engineered features transfer better across assets is an open, testable question.

## Papers
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: 144 features in 9 groups (u1–u9) following Kercheval & Zhang (2015); no order-flow features.
- [[2026-12-02_zhang_deeplob]]: argues against hand-crafted features and uses only the raw 40 level prices and volumes.
- [[2026-12-06_cont_price-impact-of-order-book-events]]: defines [[Order Flow Imbalance]], the hand-built feature with the strongest documented link to short-horizon price moves (R² 65% vs 32% for trade imbalance). Its slope scales with 1 / depth, so OFI ÷ depth is a candidate scale-free feature for transfer.
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: LightGBM on 20 engineered features is the strongest baseline against a pre-trained order-flow model. It still leads 15 s – 5 min volatility on BTC/ETH and 60 s volatility on spot FX and gold.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: GBDT and logistic regression on 28 hand-crafted microstructure features are the bar. A frozen pre-trained transformer ([[LOBRE]]) matches them; no tuned end-to-end deep model in the study does. AAF-only pre-training beats both feature models on all 6 pre-training assets (abstract only).
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: 11 hand-built, mostly relative features (fraction ahead, size match with recent adds, log queue length, distance from best quote, ...) feed a tiny model for queue-position estimation. One feature, size match, carries most of the signal (+3.6 pp error without it on AAPL), and the feature set transfers from AAPL to 71 stocks and to futures.

## Related concepts
[[Limit Order Book]] · [[Feature Normalisation]] · [[DeepLOB]] · [[FI-2010]] · [[Order Flow Imbalance]] · [[TickSSM]] · [[LOBRE]] · [[Queue Position]]
