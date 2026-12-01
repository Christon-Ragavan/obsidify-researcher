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

## Related concepts
[[Transfer Learning]] · [[Universal Model]]
