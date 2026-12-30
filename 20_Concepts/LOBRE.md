---
type: concept
aliases: [LOBRE model, LOB Representation Encoder, Aggregate Activity Forecasting, AAF]
tags: [concept, model]
---
# LOBRE

## Definition
A transformer encoder by Linna, Baltakys & Kanniainen (2026) that reads irregular Nasdaq Level-3 message streams, one message per token. It is pre-trained without labels with **Aggregate Activity Forecasting (AAF)**, which trains the pooled sequence representation to predict future order-flow aggregates, optionally combined with BERT-style masked message modelling (MMM). Downstream, the encoder is frozen and only a small task head is trained. (Details from the abstract only; the name's expansion isn't given there, so the alias "LOB Representation Encoder" is a guess.)

## Why it matters for LOB / transfer learning
It's a pre-trained LOB encoder built for the low-label, new-asset setting: frozen, it beats the same transformer trained from scratch on every one of 12 assets (6 of them held out) and holds up on 6 more assets from other sectors six months later. Its ablation shows that the pre-training objective decides whether a frozen representation is useful: MMM alone isn't, AAF is.

## Papers
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: introduces LOBRE and AAF. Frozen encoder +0.049 Macro-F1 over from-scratch on average across 12 assets, largest gain with 1 day of labels; matches GBDT and logistic regression on 28 hand-crafted features. Adding AAF to MMM: +0.055 (0.039 survives readout retraining). AAF alone, frozen, beats both feature models on all 6 pre-training assets (abstract only).
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: same last author (Kanniainen). Introduces RISTO, a factored message tokenizer, and finds it better calibrated than the LOBERT-style joint vocabulary used by LOBRE's predecessor; no pre-training in that paper (abstract only).

## Related concepts
[[Self-Supervised Learning]] · [[Pre-training and Fine-tuning]] · [[Parameter-Efficient Fine-tuning]] · [[Level-3 Order Book Data]] · [[Attention Mechanism]] · [[Order Flow Imbalance]] · [[TickSSM]] · [[TransLOB]] · [[LOB Tokenization]]
