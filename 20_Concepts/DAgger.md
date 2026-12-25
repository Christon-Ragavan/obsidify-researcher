---
type: concept
aliases: [Dataset Aggregation, DAgger training, imitation learning with DAgger, exposure bias, compounding error]
tags: [concept, method]
---
# DAgger

## Definition
Dataset Aggregation (Ross, Gordon & Bagnell, 2011): an imitation-learning method for models whose own outputs shape the inputs they see next. Train on expert (ground-truth) trajectories, roll the model out, label the states it actually visits with the expert's answer, add them to the training set, retrain, and repeat. It fixes the mismatch between training on perfect histories and running on the model's own, imperfect ones (compounding error, also called exposure bias).

## Why it matters for LOB / transfer learning
Any LOB model that feeds its own estimates back in, such as a recursive state estimate, an autoregressive order-flow generator or multi-step forecasts, faces the same train/rollout mismatch. It is a form of distribution shift created by the model itself, separate from shift across assets or time, and worth controlling for before attributing errors to the market.

## Papers
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: three DAgger passes, starting from a proportional-rule rollout, train an online [[Queue Position]] estimator whose state depends on its own past predictions; an impact-weighted loss weights each cancel by how much it moves the position.

## Related concepts
[[Queue Position]] · [[LOB Simulation]] · [[Non-Stationarity]] · [[Domain Adaptation]]
