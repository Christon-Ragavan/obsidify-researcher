---
type: concept
aliases: [TickSSM 4, TickSSM 3, TickSSM v2, TickSSM v1, TickSSM model]
tags: [concept, model]
---
# TickSSM

## Definition
A family of small continuous-time order-flow models by Anubhav Pandey (IIT Delhi); v1–v3 are self-supervised foundation models. In v1–v3 a Mamba-style [[State Space Model]] reads raw trade streams one trade at a time, with the time gap between trades setting the step size of the state update, so it runs at O(1) cost per tick with a constant-size state. v1/v2 are 2.73M parameters and need a linear probe per horizon. v3 (3.54M) adds causal microstructure inputs (rolling volatility, intensity and [[Order Flow Imbalance]]), one nested multi-horizon head (5 s – 15 min) and a frozen-backbone online "RunAdapter". v4 (Nano 179K / Micro 389K / Base 1.43M) adds 10-level Level-2 depth, bounded oscillatory SSM blocks and a net-of-spread execution head, and is trained from scratch rather than pre-trained. Code: github.com/koderAP/tickssm (v1–v3, MIT) and github.com/koderAP/tickssm-4 (v4); weights on Hugging Face (koderAP; v4 Apache-2.0).

## Why it matters for LOB / transfer learning
It's pre-trained on trades from four asset classes (crypto futures, Nasdaq equities, FX, gold) and evaluated zero-shot on unseen assets and venues, so it's a ready-made pretrained baseline for cross-asset and cross-market experiments. Up to v3 the inputs are trades only (no book depth), which is a limitation for LOB work and possibly a reason it transfers. v4 adds depth and is tested on unseen coins within one venue (Binance perpetuals), which gives a first, confounded depth-vs-trades comparison.

## Papers
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: introduces v3. Zero-shot 60 s volatility RankIC +0.809 on an unseen coin (SUIUSDT, 60 days) and best on Polymarket (+0.418 vs LightGBM +0.350), but venue-fitted LightGBM or HAR lead on FX, gold and 2012 Nasdaq.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: introduces v4 (Nano 179K, Micro 389K, Base 1.43M). Adds 10-level L2 depth + book deltas, oscillatory bounded-state SSM blocks, a GRU and a net-of-spread head; trained from scratch on 3 Binance coins. Beats frozen v3 and DeepLOB-GRU on seen + unseen coins 2 and 4–6 months out (Base +1,015 / +129 bps vs DeepLOB-GRU +782 / −404). Trades-only v4 also beats v3 on SUIUSDT (VolIC .816 vs .684).

## Related concepts
[[State Space Model]] · [[Transaction Costs]] · [[Binance Futures]] · [[Pre-training and Fine-tuning]] · [[Self-Supervised Learning]] · [[Universal Model]] · [[Realized Volatility]] · [[Order Flow Imbalance]] · [[Parameter-Efficient Fine-tuning]]
