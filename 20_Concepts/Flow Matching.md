---
type: concept
aliases: [conditional flow matching, CFM, flow-matching model]
tags: [concept]
---
# Flow Matching

## Definition
A way to train generative models: a neural network learns a velocity field that moves samples from simple noise to the data distribution along chosen paths. Sampling integrates that field. It is closely related to diffusion models, often with simpler training and faster sampling. "Conditional" flow matching conditions the field on context, such as past order-book history.

## Why it matters for LOB / transfer learning
One of the current backbones for generative LOB models and simulators. Like any pre-trained generator, it raises the question of how to adapt it to new assets, regimes or actions without retraining from scratch.

## Papers
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: conditional flow matching for an agent-responsive LOB simulator, with a frozen passive flow and an adaptable action-residual flow (abstract only).

## Related concepts
[[LOB Simulation]] · [[Pre-training and Fine-tuning]] · [[Self-Supervised Learning]]
