---
type: map
tags: [map, gaps]
---
# Research Gaps

Open questions and gaps the agent spots while reading. Each one links to the papers behind it.
Christon: promote the good ones into thesis ideas.

| Gap / question | Evidence (papers) | Spotted | Thesis potential |
|---|---|---|---|
| Does a universal pooled LOB model still beat asset-specific ones **across venues and asset classes** (Nasdaq → European exchanges, futures, crypto)? The 2018 evidence is one venue, one asset class. | [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-01 | High: a direct cross-market extension of the classic result |
| Does a short **fine-tuning** step on the target stock add anything on top of a universal model? The paper only tests zero-shot transfer. | [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-01 | High: separates "universal" from "universal + adapted" |
| How much of the universal model's gain is **more data** vs **shared structure**? Needs a sample-size-matched comparison (one stock's long history vs many stocks). | [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-01 | Medium: clean ablation, good for a methods chapter |
| Universality is measured by directional accuracy only. Does it hold for **economically meaningful targets** (after costs, fixed-horizon returns)? | [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-01 | Medium |
| Does **per-instrument normalisation** drive cross-asset transfer? DeepLOB z-scores each stock with its own last 5 days; Sirignano & Cont found normalisation unnecessary. Neither ran a clean ablation of normalisation on the transfer gap. | [[2026-12-02_zhang_deeplob]] · [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-02 | High: cheap ablation, directly about domain adaptation |
| How does zero-shot transfer scale with the **number of source assets** (5 in DeepLOB, ~500 in Sirignano & Cont)? And does transfer beat a model trained on the target? DeepLOB has no target-trained baseline. | [[2026-12-02_zhang_deeplob]] · [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-02 | High: a source-pool scaling curve is a clear thesis figure |
| Papers use **incompatible labels** (event-time direction vs smoothed k-step classes, two smoothing formulas, unreported α), so transfer gaps can't be compared across papers. Needs one fixed labelling protocol for transfer benchmarks. | [[2026-12-02_zhang_deeplob]] · [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-02 | Medium: a protocol contribution, good for a benchmark chapter |
| Why does the DeepLOB transfer gap **shrink with horizon** (−1.55 → −0.06 points from k = 20 to 100)? Are short-horizon moves more stock-specific (tick size, queue sizes)? | [[2026-12-02_zhang_deeplob]] | 2026-12-02 | Medium |
| Can [[FI-2010]] host a **leave-one-stock-out** split? The original protocol keeps all 5 stocks in train and test, so the field's most-used benchmark has never been used as a public cross-asset test. Depends on whether stocks can be separated in the released files. | [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] · [[2026-12-02_zhang_deeplob]] | 2026-12-03 | High: a cheap, fully reproducible transfer benchmark |
| **Normalisation as a confound.** On FI-2010 the same baseline gains ~13 F1 points from z-score vs raw inputs, and the paper doesn't say whether statistics are past-only. Combined with DeepLOB's rolling per-stock z-score, a clean ablation (global vs per-asset, past-only vs full-period) is overdue. | [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] · [[2026-12-02_zhang_deeplob]] · [[2026-12-01_sirignano_universal-features-of-price-formation]] | 2026-12-03 | High: extends the 2026-12-02 normalisation gap with in-domain evidence |
| One fixed **relative threshold (0.002)** for all stocks makes class balance stock-dependent. In cross-asset transfer, should thresholds be set per asset (e.g. by volatility or tick size) so source and target tasks match? | [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] | 2026-12-03 | Medium: links labelling to domain shift |
| Do **hand-crafted** features (some scale- or tick-dependent) transfer across assets better or worse than **learned** features from raw levels? No paper so far compares them under a transfer split. | [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] · [[2026-12-02_zhang_deeplob]] | 2026-12-03 | Medium |

Back to [[_Index]]
