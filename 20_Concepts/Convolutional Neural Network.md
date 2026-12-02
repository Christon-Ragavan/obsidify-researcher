---
type: concept
aliases: [CNN, ConvNet, convolutional network, Inception module]
tags: [concept, model]
---
# Convolutional Neural Network

## Definition
A neural network that applies small learned filters across its input and shares their weights across positions. On LOB data the filters usually slide over price levels (spatial structure) and over time steps, turning raw prices and volumes into learned features.

## Why it matters for LOB / transfer learning
Convolution layers are the usual feature extractor in front of a sequence model in LOB deep learning. Because the same filters are applied at every level and time step, the features they learn (e.g. imbalance between bid and ask volume) are plausible candidates for what transfers across assets.

## Papers
- [[2026-12-02_zhang_deeplob]]: 1×2 and 1×10 filters combine price-volume pairs, then bid and ask sides, then all 10 levels; an Inception module adds several time scales. No pooling outside Inception, because pooling caused under-fitting.

## Related concepts
[[DeepLOB]] · [[LSTM]] · [[Limit Order Book]]
