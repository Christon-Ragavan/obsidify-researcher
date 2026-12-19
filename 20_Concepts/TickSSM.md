---
type: concept
aliases: [TickSSM 3, TickSSM v2, TickSSM v1, TickSSM model]
tags: [concept, model]
---
# TickSSM

## Definition
A family of small, self-supervised, continuous-time order-flow foundation models by Anubhav Pandey (IIT Delhi). A Mamba-style [[State Space Model]] reads raw trade streams one trade at a time, with the time gap between trades setting the step size of the state update, so it runs at O(1) cost per tick with a constant-size state. v1/v2 are 2.73M parameters and need a linear probe per horizon. v3 (3.54M) adds causal microstructure inputs (rolling volatility, intensity and [[Order Flow Imbalance]]), one nested multi-horizon head (5 s – 15 min) and a frozen-backbone online "RunAdapter". Code: github.com/koderAP/tickssm; weights on Hugging Face (koderAP), MIT.

## Why it matters for LOB / transfer learning
It's pre-trained on trades from four asset classes (crypto futures, Nasdaq equities, FX, gold) and evaluated zero-shot on unseen assets and venues, so it's a ready-made pretrained baseline for cross-asset and cross-market experiments. Inputs are trades only (no book depth), which is a limitation for LOB work and possibly a reason it transfers.

## Papers
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: introduces v3. Zero-shot 60 s volatility RankIC +0.809 on an unseen coin (SUIUSDT, 60 days) and best on Polymarket (+0.418 vs LightGBM +0.350), but venue-fitted LightGBM or HAR lead on FX, gold and 2012 Nasdaq.

## Related concepts
[[State Space Model]] · [[Pre-training and Fine-tuning]] · [[Self-Supervised Learning]] · [[Universal Model]] · [[Realized Volatility]] · [[Order Flow Imbalance]] · [[Parameter-Efficient Fine-tuning]]
