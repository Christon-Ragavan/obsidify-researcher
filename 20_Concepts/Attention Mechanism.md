---
type: concept
aliases: [attention, self-attention, temporal attention, transformer attention]
tags: [concept, method]
---
# Attention Mechanism

## Definition
A neural network layer that weights parts of its input (time steps, price levels or features) by learned relevance scores and combines them. Self-attention is the core of Transformers; lighter variants (temporal attention, axial attention, bilinear attention) appear in many LOB models.

## Why it matters for LOB / transfer learning
Attention is the dominant design choice in recent LOB models, and it underpins the Transformer backbones used in pre-trained / foundation models. For transfer, a question is whether attention learns market-general patterns or memorises a benchmark: on FI-2010 attention models lead, but on new data their advantage mostly disappears.

## Papers
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: five of the six best models on FI-2010 use attention (e.g. BinCTABL, DLA, AxialLOB, DeepLOBAtt). On LOB-2021/2022 all models fall within ≈ 48–61 F1.

- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: [[TransLOB]], a small causal Transformer (2 shared-weight blocks, 3 heads, d = 15) after dilated convolutions. Reports FI-2010 F1 88.7 at k = 10. Most attention goes to the most recent time steps.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: [[RelaLOB]] uses window attention over the last 200 book states plus a separate bid-ask branch.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: [[LOBRE]], a transformer encoder over irregular Level-3 message streams (one message per token), pre-trained self-supervised and used frozen (abstract only).

## Related concepts
[[TransLOB]] · [[Self-Supervised Learning]] · [[DeepLOB]] · [[LSTM]] · [[Convolutional Neural Network]] · [[Pre-training and Fine-tuning]] · [[LOBCAST]] · [[RelaLOB]] · [[LOBRE]]
