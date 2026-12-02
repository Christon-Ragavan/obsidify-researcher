---
type: concept
aliases: [Long Short-Term Memory, LSTM network]
tags: [concept, model]
---
# LSTM

## Definition
Long Short-Term Memory network: a recurrent neural network with gated memory cells, which lets it keep information over long sequences. A standard sequence model for order book and order flow data.

## Why it matters for LOB / transfer learning
Many LOB models are built on LSTMs, often with convolution layers in front. The hidden state summarises the order flow history, so how well it transfers depends on whether those history patterns are shared across assets.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: 3 LSTM layers (50 units each) plus a ReLU layer, trained on pooled Nasdaq data. Beats a feed-forward (Markovian) network.
- [[2026-12-02_zhang_deeplob]]: a 64-unit LSTM after convolution and Inception layers; the authors note it needs ~10× fewer parameters than a fully connected layer of the same width.

## Related concepts
[[Long Memory]] · [[Mid-Price Prediction]] · [[Universal Model]] · [[DeepLOB]] · [[Convolutional Neural Network]]
