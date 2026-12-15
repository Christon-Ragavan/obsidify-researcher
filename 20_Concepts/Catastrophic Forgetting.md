---
type: concept
aliases: [forgetting, source drift, negative backward transfer]
tags: [concept]
---
# Catastrophic Forgetting

## Definition
When a model is fine-tuned on a new task or domain and loses performance on what it learned before. Measured as the change in source-task performance after adaptation.

## Why it matters for LOB / transfer learning
A multi-asset LOB model fine-tuned on a new stock or a new regime may get worse on the original stocks. If one model is meant to serve all assets, transfer results should report both the target gain and the source drift. So far, LOB transfer papers in the brain report only the target side.

## Papers
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: reports "no-action drift" after adapting a LOB simulator to new order sizes. Full updating drifts by 0.3236; a frozen passive generator plus gated adapter drifts by 0 (by construction). Abstract only.

## Related concepts
[[Parameter-Efficient Fine-tuning]] · [[Pre-training and Fine-tuning]] · [[Non-Stationarity]] · [[Transfer Learning]]
