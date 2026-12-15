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

## Related concepts
[[Transfer Learning]] · [[Universal Model]] · [[Self-Supervised Learning]] · [[TransLOB]] · [[Parameter-Efficient Fine-tuning]] · [[Catastrophic Forgetting]]
