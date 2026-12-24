---
type: concept
aliases: [time series foundation model, TSFM, Chronos, Chronos-2, Chronos-Bolt, TimesFM, Kronos, generic foundation model]
tags: [concept, model]
---
# Time-Series Foundation Model

## Definition
A large model pre-trained on many unrelated time series (energy, traffic, retail, finance, synthetic data) so that it can forecast a new series zero-shot, with no training on it. Examples: Amazon's Chronos family (Chronos-Bolt, Chronos-2), Google's TimesFM (2.5, 3.0) and Kronos (pre-trained on financial candlestick data). They can also be adapted by training a small head on their embeddings.

## Why it matters for LOB / transfer learning
They are the "off-the-shelf" end of the transfer spectrum: if a generic model forecasted market microstructure well zero-shot, no LOB-specific pre-training would be needed. So far the evidence is that they don't: market-specific models trained on far less data beat them, and they need at least a trained head. A generic TS foundation model with a linear head is still a cheap, honest baseline row for a LOB transfer table.

## Papers
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: six of them on intraday US-stock volatility and volume. Zero-shot (5 sessions of context) volatility QLIKE ranges from 0.1438 (TimesFM 2.5) to 0.8774 (Kronos-base), vs 0.1330 for fine-tuned [[HERMES]]. Linear heads close most of the gap (TimesFM 3.0 head 0.1378) and, with only 10k samples, beat fine-tuned HERMES on volume by about 1%.

## Related concepts
[[Pre-training and Fine-tuning]] · [[HERMES]] · [[TickSSM]] · [[Transfer Learning]] · [[Universal Model]] · [[Self-Supervised Learning]]
