---
type: concept
aliases: [HERMES model, HERMES foundation model]
tags: [concept, model]
---
# HERMES

## Definition
A small pre-trained foundation model for intraday forecasting (Iosifidis, 2026). An encoder-only Transformer (width 256, 3 / 6 / 12 layers, about 2.4M / 4.8M / 9.5M parameters) reads a scale-free window of 30–120 one-minute bars plus a daily context token of four scalars, and outputs the 0.1 / 0.5 / 0.9 quantiles of future high, low, close, volume and realised volatility at 5, 15, 30 and 60 minutes. Pre-trained on 22.5 years of US one-minute bars (1,971 tickers). Code and models: github.com/IosifidisAlekos/HERMES. Not to be confused with the 2025 "Hermes" hypergraph model for stock time series (arXiv 2509.23668).

## Why it matters for LOB / transfer learning
It isn't a LOB model (bars only), but it is a public, controlled example of the pre-train → transfer recipe on market data: scale-free inputs, a context token that hands back the removed scale, multi-horizon quantile pre-training, and transfer by linear probe, fine-tuning or pre-trained forecast head. Its comparison grid (from scratch, random encoder, generic time-series foundation models) is a template for LOB pre-training experiments.

## Papers
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: introduces the model. Fine-tuned, next-hour volatility QLIKE 0.1330 vs 0.1354 (GRU) and 0.1356 (same network from scratch); beats Chronos, TimesFM and Kronos zero-shot and with linear heads. 3 layers ≈ 12 layers.

## Related concepts
[[Time-Series Foundation Model]] · [[Pre-training and Fine-tuning]] · [[Feature Normalisation]] · [[Realized Volatility]] · [[Probabilistic Forecasting]] · [[Attention Mechanism]] · [[TickSSM]] · [[LOBRE]]
