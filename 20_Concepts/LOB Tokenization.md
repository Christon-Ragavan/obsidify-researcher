---
type: concept
aliases: [order book tokenization, order book tokenisation, LOB tokenisation, message tokenization, tokenizer, RISTO, factored tokenization, LOBERT-style encoding]
tags: [concept, method]
---
# LOB Tokenization

## Definition
How order book events (or snapshots) are turned into tokens a sequence model can read. Two families so far: a **joint vocabulary**, where every combination of message fields (event type, side, price level, size bin) is one token, as in LOBERT-style encodings; and a **factored** tokenizer, where each field gets its own small embedding table and continuous quantities are kept as numeric residuals, as in RISTO. The alternative to tokenizing at all is a fixed snapshot tensor ([[DeepLOB]] style).

## Why it matters for LOB / transfer learning
The tokenizer decides what a pre-trained model can reuse on a new asset. A joint vocabulary built from one stock's price and size bins may not mean the same thing on another stock (different tick size, typical order size), while factored fields expressed in relative units are closer to asset-invariant. It's the message-level version of the [[Feature Normalisation]] question, and it fixes the vocabulary a LOB foundation model is pre-trained on.

## Papers
- [[2026-12-30_shadbolt_risto-factored-order-book-tokenization]]: introduces RISTO (factored per-field embeddings + continuous residuals). Best-calibrated input under both an LSTM and a Transformer on 94 days of LOBSTER AAPL/TSLA/NVDA, ahead of a LOBERT-style joint vocabulary and a raw book tensor; more discriminative than LOBERT-style at confidence ≥ 0.6 (abstract only). A secondary summary gives 22 field vectors vs 768 joint rows.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: [[LOBRE]] tokenises raw Nasdaq Level-3 messages, one message per token, and pre-trains a transformer on them (abstract only; tokenizer details not read).

## Related concepts
[[Level-3 Order Book Data]] · [[LOBRE]] · [[Self-Supervised Learning]] · [[Pre-training and Fine-tuning]] · [[Feature Normalisation]] · [[RelaLOB]] · [[Probabilistic Forecasting]] · [[Attention Mechanism]]
