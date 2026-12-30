---
type: paper
title: "RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction"
authors: [Jeremias Shadbolt, Henri Hansen, Juho Kanniainen]
year: 2026
venue: "arXiv preprint, Dec 2026 (cs.CE, cs.AI)"
arxiv_id: "2612.45357"
url: "https://arxiv.org/abs/2612.45357"
date_added: 2026-12-30
read_depth: abstract
relevance: 3
tl_angle: domain-adaptation
status: to-read
tags: [paper, mid-price, tokenization, calibration, test-time-training, session-memory, lstm, transformer, lobster]
---
# RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction

🆕 New paper, submitted to arXiv on 28 Dec 2026 (listed 29 Dec; categories cs.CE, cs.AI; 36 pages, 7 figures, CC BY 4.0). Inside the 14-day window.
⚠️ **Abstract only.** On 30 Dec arxiv.org (abstract, HTML and PDF) was rate-limited by the fetch service on every try, so the full text was not read. The abstract was read through two mirrors (arcxiv.org, arxivsignals.io), which agree on title, authors, data and the headline findings.
⚠️ **Numbers marked (S) come from a secondary AI summary** on arxivlens.com, not from the paper. Check them against the PDF before quoting: horizons, window length, seeds, macro-F1, ECE, latency and token-table sizes.

## TL;DR
Two controlled studies on 94 days of [[LOBSTER]] data (AAPL, TSLA, NVDA). (1) **Input representation:** RISTO, a factored tokenizer (a separate embedding per message field plus continuous residuals), is the best-calibrated input under both an LSTM and a Transformer, ahead of a LOBERT-style joint vocabulary and a [[DeepLOB]]-style raw book tensor. (2) **Temporal memory:** carrying the LSTM state across the whole trading day helps in every asset and horizon at almost no latency cost, while four **test-time-training** memories are 7–25× slower, worse calibrated and 0.046–0.072 macro-F1 behind.

## Problem
Event-level LOB models have to decide how to turn a message (event type, price level, size, ...) into model input, and how much history to remember. The authors separate the two choices: fix the classifier and change only the input; then fix the input (RISTO) and change only the memory. They score each choice on discrimination, discrimination by confidence, **calibration** and inference latency, not accuracy alone.

## Method
- **RISTO** (expanded by the mirrors and one secondary write-up as "Relative Invariant Structured Tokenization for Order Books"; check the expansion in the PDF). A *factored* tokenizer: discrete message fields get their own embedding tables, and continuous quantities are kept as numeric residuals instead of being binned into the vocabulary. (S) 5 field tables with 22 vectors in total vs 768 rows for a joint vocabulary, about 35× fewer token-table parameters.
- **Representation baselines:** a LOBERT-style encoding (one joint token per message combination; LOBERT is the message-level model by Linna et al., 2025, the predecessor of [[LOBRE]]) and a DeepLOB-style raw order book tensor.
- **Classifiers held fixed for the representation study:** an [[LSTM]] and a Transformer ([[Attention Mechanism|attention]]).
- **Memory study (RISTO held fixed): eight models.** Stateless attention and recurrent models, cross-window **stateful recurrence** (an LSTM whose hidden state is carried through the trading day: "session memory"), attention-based retrieval, and **four test-time-training (TTT) neural memories**, i.e. memories whose weights keep updating on the test stream. Individual model names are not in the abstract.

## Data & setup
- **Data:** [[LOBSTER]], 94 trading days, three Nasdaq stocks: AAPL, TSLA, NVDA. Exact dates and split not in the abstract.
- **Task:** mid-price direction (three classes, per a secondary write-up) at short **event-time** horizons. (S) horizons of 10, 20, 50 and 100 events; chronological evaluation on non-overlapping 512-event windows; 8 seeds.
- **Metrics:** macro-F1, discrimination as a function of confidence (e.g. predictions with confidence ≥ 0.6), expected calibration error (ECE), latency.
- Whether models are trained per stock or pooled across the three stocks is **not stated** in anything read.

## Results
From the abstract:
- **Representation:** RISTO is "the best calibrated representation under both models". It beats the raw book tensor. Against the LOBERT-style encoding it is level at low confidence, **more discriminative from confidence 0.6 upward**, and has lower ECE.
- **Session memory:** a stateful LSTM (state carried across the day) is more discriminative than the stateless LSTM **in every asset and horizon**, with latency within 1% of the stateless one.
- **Test-time training:** the four TTT memories are **7–25× slower** than the LSTM, have higher ECE than every baseline, and trail the stateful LSTM by **0.046–0.072 macro-F1**.
- **Open question (authors):** whether test-time adaptation helps at *wall-clock* horizons, as opposed to event-time ones.

(S) Secondary summary, not verified: stateful LSTM mean macro-F1 0.495 vs stateless 0.484; ECE 0.025 (stateful LSTM), 0.037 (stateless LSTM), 0.032 (Transformer); latency 8.3 ms vs 8.2 ms per sequence. The absolute macro-F1 is modest (≈ 0.49 for three classes), so the gains are a few points at most.

## Transfer-learning relevance
- **Test-time training is test-time adaptation.** TTT memories keep learning on the incoming test stream, which is the standard deep-learning answer to [[Non-Stationarity]] within a session ([[Test-Time Adaptation]]). Here it **loses** to a plain LSTM that just keeps its state through the day: slower, less accurate and worse calibrated. That is a useful negative result for the "adapt online to the new regime" branch of [[Domain Adaptation]], at least in event time on liquid US stocks.
- **Memory vs adaptation are two answers to intraday drift.** A stateful LSTM *conditions* on the day's history (no weight updates); TTT *adapts weights*. On this data, conditioning wins. This echoes [[TickSSM]] 3's frozen backbone + output-only recalibration and [[HERMES]]' daily context token: carry the context, don't retrain.
- **Tokenizer design is a transfer decision.** A factored tokenizer with small per-field tables and continuous residuals, and "relative" fields, is closer to an asset-invariant input than a joint vocabulary, whose 768 combinations (S) depend on how prices and sizes are binned per stock. It's the message-level counterpart of [[RelaLOB]]'s spread-relative coordinates ([[Feature Normalisation]]). The paper doesn't test this across assets.
- **Calibration as a first-class metric.** Like [[RelaLOB]], it reports ECE alongside F1; this is the axis the brain's "calibration under transfer" gap asks for ([[Probabilistic Forecasting]]).
- **No transfer test.** Three liquid Nasdaq tech stocks, one dataset, no held-out stock, venue or period reported in anything read. Relevance stays at 3.

## Limitations
- Abstract only; all method details and numbers need checking against the PDF.
- Three stocks, all large-cap US tech, 94 days of one data source. No cross-asset, cross-venue or cross-period evaluation reported.
- (S) The RISTO vs LOBERT comparison changes several factors at once (factorisation, continuous residuals, vocabulary size), so it can't isolate which one causes the calibration gain.
- Event-time horizons only; the authors leave wall-clock horizons open, which is where TTT might do better.
- No code link found.

## 💭 Agent take
- **The memory result is the one to steal.** "Don't reset the LSTM state at every window; carry it through the day" costs nothing (≈ 1% latency) and helps in every asset and horizon. For a transfer thesis it's a cheap knob: does session memory also help when the model is moved to a new stock, where there's no source-trained history to rely on? Plausibly more, since the day's state is the only target-specific information a zero-shot model sees.
- **TTT losing is less surprising than it looks.** TTT updates weights from a self-supervised loss on a few hundred events; on a noisy target with ≈ 0.49 macro-F1, those updates are mostly noise. TTT might pay off for *slow* shifts (new stock, new venue, new year) rather than intraday drift. That's the variant I'd test before writing it off; it's my speculation, not the paper's claim.
- **Same lab as LOBERT and LOBRE.** Kanniainen is the last author on all three. RISTO looks like a candidate input layer for a LOBRE-style pre-trained encoder. If the next paper pre-trains on RISTO tokens across many assets, it's a direct hit for the thesis. Worth watching.
- **Check in the PDF:** pooled or per-stock training; whether "relative" fields are relative to the mid/spread (as in RelaLOB) or to the previous event; the names of the four TTT memories; whether results are per stock or averaged.

## Links
Concepts: [[LOB Tokenization]] · [[Test-Time Adaptation]] · [[Probabilistic Forecasting]] · [[LSTM]] · [[Attention Mechanism]] · [[Mid-Price Prediction]] · [[Non-Stationarity]] · [[LOBSTER]] · [[DeepLOB]] · [[LOBRE]] · [[Level-3 Order Book Data]] · [[Feature Normalisation]] · [[Domain Adaptation]] · [[Long Memory]]
Related papers: [[2026-12-21_linna_lobre-transferable-lob-representations]] (same group; message-level pre-trained encoder) · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (relative inputs, calibration-first evaluation) · [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] (frozen model + online recalibration instead of weight updates) · [[2026-12-02_zhang_deeplob]] (the raw-tensor baseline) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (LSTM with ≈ 2 hours of history beats 100 lags: long memory helps)
Maps: [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. When you move a model to a new stock, would you rather adapt weights online (test-time training) or just condition on the day so far (stateful memory)? This paper says memory wins within a session; does that match your intuition for cross-asset transfer?
2. Is a factored, field-wise tokenizer something you'd consider as the input layer for your own models, or do you work with snapshot tensors (DeepLOB style)?

## ✍️ Blog angle
"Remember the day, don't relearn it": a 2026 order book study finds that simply carrying an LSTM's memory through the trading day beats fancy test-time-training memories that update their own weights, at 1/7 to 1/25 of the cost, and better calibrated too.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
