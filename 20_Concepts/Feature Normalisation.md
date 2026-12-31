---
type: concept
aliases: [normalisation, normalization, feature normalization, z-score, min-max scaling, decimal precision, input scaling, standardisation]
tags: [concept]
---
# Feature Normalisation

## Definition
Rescaling input features before training, e.g. z-score (subtract mean, divide by standard deviation), min-max (map to [0, 1]) or decimal precision (divide by a power of 10). What matters as much as the formula is *where the statistics come from*: the whole dataset, the training set, a rolling window of past data, or each asset separately.

## Why it matters for LOB / transfer learning
LOB prices and volumes live on very different scales across stocks and over time. Per-asset, past-only normalisation is the simplest form of [[Domain Adaptation]]: it puts every stock on one scale before the model sees it. If statistics leak from the test period, it also inflates results. For transfer work it should be reported, and ideally ablated, rather than treated as plumbing.

## Papers
- [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: releases [[FI-2010]] in z-score, min-max and decimal-precision versions. Switching from raw to z-score lifts the RBF baseline's F1 at k=5 from 0.327 to 0.459. Doesn't say whether statistics are past-only.
- [[2026-12-02_zhang_deeplob]]: z-scores each stock with the mean and standard deviation of its own previous 5 days. Not ablated.
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: reports that normalisation did not help the universal model.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: z-score normalises its LOBSTER datasets (statistics window not checked); finds raw LOB features worked better than the stationary features CNNLSTM's authors recommended.
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: z-scores with the previous day's mean and standard deviation (past-only, per day). Not ablated.
- [[2026-12-06_cont_price-impact-of-order-book-events]]: suggests a mechanism-based normalisation. Price impact scales as 1 / depth (λ̂ = 0.98), so dividing order flow by average depth puts stocks on a common impact scale.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: the first clean normalisation ablation on a held-out-stock split. Spread-relative coordinates ([[RelaLOB]]) beat training-set z-scores by ΔNLL −0.0176 on new dates but −0.0352 on **non-training stocks** (macro-F1 +1.23 vs +2.99 points), and beat adaptive normalisation (SafeBiN) too. Numbers from a secondary summary, not yet checked against the PDF.
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: per-window scale-free inputs for minute bars: prices as log(p / last close) / window σ, volume as a window z-score of log(1 + v). The scale removed is handed back through a daily context token (volatility and volume vs their 20-day means, mean volatility level). Not ablated on its own, but adding the context token (with realised-volatility targets) gives the largest objective gain.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: scale-free depth: prices as arcsinh of the distance from mid × 10⁴, depth as log(1 + v) centred per snapshot, so coins with very different price levels share one input space. Not ablated against z-scores.

## Related concepts
[[Domain Adaptation]] · [[Non-Stationarity]] · [[Handcrafted LOB Features]] · [[FI-2010]] · [[Order Flow Imbalance]] · [[RelaLOB]] · [[HERMES]]
