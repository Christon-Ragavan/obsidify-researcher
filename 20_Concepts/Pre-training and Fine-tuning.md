---
type: concept
aliases: [pretraining, fine-tuning, foundation model]
tags: [concept]
---
# Pre-training and Fine-tuning

## Definition
Training a model on a large, broad dataset first (pre-training), then adapting it to a specific target with less data (fine-tuning).

## Why it matters for LOB / transfer learning
A possible route to LOB foundation models: pre-train on many assets, then fine-tune on a new or illiquid one.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: the "pool many assets, train one big model" idea behind LOB foundation models, tested in 2018 without a fine-tuning step.
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: an early call (2020) for LOB models to "implement self-supervision as pretraining", made after a from-scratch Transformer overfit FI-2010. Not tested in the paper.
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: pre-train, then adapt with a frozen backbone. A LOB simulator keeps its pre-trained passive generator fixed and updates only a gated action residual for new order sizes. Slightly worse on the new task than full updating (MAE 0.4788 vs 0.4707), but no drift on the old one (abstract only).
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: the first cross-asset-class pre-training result in the brain. A 3.54M-parameter [[TickSSM]] is pre-trained self-supervised on trades from crypto futures, Nasdaq equities, FX and gold, then used zero-shot, with a frozen-state probe, or with an online output adapter. Zero-shot wins only on a venue with no history (Polymarket); where target data exist, a probe or a venue-fitted LightGBM/HAR is as good or better.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: pre-train on 6 Nasdaq assets, freeze, train a small head on 1 or 15 days of labels. Beats the same transformer from scratch on all 12 assets (6 held out; +0.049 Macro-F1 on average, largest with 1 day of labels) and on 6 more assets from other sectors six months later; ties GBDT on 28 hand-crafted features (abstract only).
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: a controlled pre-training test on market data (one-minute bars, not LOBs). Fine-tuned [[HERMES]] beats the same network from scratch by only +1.9% on next-hour volatility and volume with ~312k labels; a frozen linear probe is almost as good as fine-tuning (QLIKE 0.1333 vs 0.1330). With 10k labels, reusing the pre-trained forecast head beats fine-tuning. Also beats generic [[Time-Series Foundation Model|time-series foundation models]].

## Related concepts
[[Transfer Learning]] · [[Universal Model]] · [[Self-Supervised Learning]] · [[TransLOB]] · [[Parameter-Efficient Fine-tuning]] · [[Catastrophic Forgetting]] · [[TickSSM]] · [[LOBRE]] · [[HERMES]] · [[Time-Series Foundation Model]]
