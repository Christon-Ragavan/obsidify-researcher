---
type: paper
title: "HERMES: A Pre-trained Foundation Model for Intraday Forecasting"
authors: [Alexandros Iosifidis]
year: 2026
venue: "arXiv preprint, 21 Dec 2026 (cs.AI)"
arxiv_id: "2612.35709"
url: "https://arxiv.org/abs/2612.35709"
date_added: 2026-12-24
read_depth: full
relevance: 3
tl_angle: pretraining
status: to-read
tags: [paper, pretraining, foundation-model, transformer, minute-bars, us-equities, volatility, volume, quantile-forecasting, time-series-foundation-models, cross-time]
---
# HERMES: A Pre-trained Foundation Model for Intraday Forecasting

🆕 New paper, arXiv 2612.35709v1, 21 Dec 2026 (inside the 14-day window). Single author: Alexandros Iosifidis, a co-author of the [[FI-2010]] benchmark paper and of LOBERT (the predecessor of [[LOBRE]]).
⚠️ **No order book data.** HERMES reads one-minute OHLCV bars, not LOB snapshots or messages. It's in the brain because it is a clean, well-controlled test of the pre-training question the thesis asks (pre-trained vs same network from scratch vs generic time-series foundation models, with [[DeepLOB]] among the baselines), from a LOB research group.
⚠️ **How it was read:** full PDF (stored copy retrieved 23 Dec), read through a fetch tool that summarises the page, in three passes. Numbers below are from those passes and match each other, but check them against Tables 2, 4, 6 and A5 before quoting.

## TL;DR
A small encoder-only Transformer (2.4–9.5M parameters) is pre-trained on 22.5 years of US one-minute bars (1,971 tickers) to predict quantiles of future high, low, close, volume and realised volatility at 5–60 minutes. Fine-tuned, it beats every supervised baseline (incl. DeepLOB, TABL, GRU) and every generic time-series foundation model on next-hour volatility and volume, but only by about 2% over the same network trained from scratch, and depth doesn't help.

## Problem
Intraday volatility and volume forecasts are usually built per task with supervised models. Generic time-series foundation models (Chronos, TimesFM, Kronos) exist but weren't built for intraday market data. The paper asks whether one market-specific pre-trained model can serve ~2,000 stocks and several downstream intraday tasks better than both.

## Method
- **Scale-free input window (Sec. 3.1):** L = 30–120 one-minute bars ending at decision time t0. Open, high, low and close become log(p / last close) / σ, where σ is the standard deviation of one-minute log returns in the window (floor 1e-4). Volume becomes a window z-score of log(1 + v) (std floor 0.25). Plus a traded flag and the time-of-session position; all clipped to [−50, 50]. So inputs don't depend on price level or volatility scale, a form of per-window [[Feature Normalisation]].
- **Daily context token (Sec. 3.2):** four scalars: window volatility vs its 20-day mean, window volume vs its 20-day mean, the level of that mean volatility, and a short-history flag (fewer than 5 active days). This gives back the scale information the window normalisation removes.
- **Architecture (Sec. 3.5):** pre-LayerNorm encoder-only Transformer, width 256, 8 heads, FFN 1,024, 3 / 6 / 12 layers ([[Attention Mechanism]]). Four query tokens, one per horizon (5, 15, 30, 60 min).
- **Pre-training objective (Sec. 3.4):** pinball loss on the 0.1 / 0.5 / 0.9 quantiles of five path functionals (high, low, close, volume, [[Realized Volatility]]) at each horizon: a multi-horizon, multi-target [[Probabilistic Forecasting|quantile forecast]]. 10 epochs, AdamW.
- **Transfer (Sec. 3.6):** three ways to move to a new task: a linear head on frozen features, full fine-tuning, and a "forecast head" that reuses the pre-trained quantile outputs ([[Pre-training and Fine-tuning]]).

## Data & setup
- **Data:** unadjusted one-minute OHLCV bars of US common stocks (FirstRate Data), regular sessions, June 2001 – November 2026. Each month, the top 500 stocks by median daily dollar volume: 1,971 tickers, 3.17M stock-days.
- **Splits (by time):** pre-training to Dec 2023; validation Jan 2024 – Jun 2025; test Jul 2025 – Nov 2026 (17 months, 353 full sessions, 200 stocks per session). Downstream training uses 40 stocks per day; how the 40 and the 200 are picked isn't stated, nor whether test stocks are excluded from pre-training (the pipeline implies they come from the same top-500 universe).
- **Pre-training size:** up to 57.7M windows per epoch (L = 30) or 41.0M (L = 120).
- **Downstream tasks:** next-60-minute volatility (QLIKE) and volume (MAE), and rest-of-day volatility and volume (beyond the 60-minute pre-training horizon). All samples (~312k) and a 10,000-sample low-data setting.
- **Baselines:** two HAR-type linear models, MLP, GRU, LSTM, adapted [[DeepLOB]] and TABL (fed bars, not order books), a random frozen encoder, the same network trained from scratch, and six [[Time-Series Foundation Model|time-series foundation models]] (Chronos-Bolt base, Chronos-2, TimesFM 2.5, TimesFM 3.0, Kronos-small, Kronos-base) zero-shot and with linear heads.
- **Uncertainty:** day-block bootstrap intervals; 3 seeds for the main model.

## Results
Next hour, L = 120, depth 3, all samples (Table 2; lower is better):

| Method | Volatility (QLIKE) | Volume (MAE) |
|---|---|---|
| HAR linear, 120 min | 0.1450 | 0.3691 |
| Random encoder + linear head | 0.1434 | 0.3674 |
| Best supervised baseline (GRU) | 0.1354 | 0.3597 |
| Same network from scratch | 0.1356 | 0.3582 |
| HERMES, linear head (frozen) | 0.1333 | 0.3519 |
| HERMES, fine-tuned | 0.1330 | 0.3515 |
| HERMES, forecast head (Table 6) | 0.1320 | 0.3535 |

- **Fine-tuned vs best baseline:** +2.4% volatility, +2.3% volume. **Fine-tuned vs from scratch:** +1.9% on both (Table 3). Forecast head vs best baseline: +3.1% [+2.1, +4.1] volatility, +1.7% [+1.6, +1.8] volume (Table 4).
- **Generic time-series foundation models, zero-shot, 5 sessions of context (Table 6):** volatility 0.1438 (TimesFM 2.5) to 0.8774 (Kronos-base); volume 0.3904 (Chronos-2) to 0.4806 (Chronos-Bolt). Fine-tuned HERMES beats the best of them by +7.5% (volatility, vs TimesFM 2.5) and +10.0% (volume, vs Chronos-2) (Table A5), with only 120 minutes + 4 daily scalars of input. Linear heads on those models close most of the gap (TimesFM 3.0 head 0.1378 / 0.3597; Chronos-2 head 0.1394 / 0.3600, Table A4), but HERMES is still better.
- **Low-data setting (10,000 samples, Table 6):** HERMES forecast head 0.1333 / 0.3548, fine-tuned 0.1379 / 0.3649, Chronos-2 head 0.1406 / 0.3612, TimesFM 3.0 head 0.1398 / 0.3614, best baseline 0.1407 / 0.3671. With little data, reusing the pre-trained forecast head beats fine-tuning, and on volume the generic-FM heads beat fine-tuned HERMES by about 1%.
- **Rest of day (beyond the pre-training horizon):** fine-tuned HERMES has the lowest supervised error (volatility 0.1148 vs DeepLOB 0.1161; volume 0.2445 vs LSTM 0.2473), but the volatility gain over the best baseline, +1.0% [−0.4, +2.5], isn't significant.
- **Design analysis (Sec. 4.4):** a 120-minute window beats 30 minutes (+4.8% volatility, +3.1% volume). 6 or 12 layers are no better than 3. 25 epochs are no better than 10. Adding realised-volatility targets and the daily context token gives the largest objective gain.
- **Code and models:** github.com/IosifidisAlekos/HERMES (per footnote 1).

## Transfer-learning relevance
- **Pre-training helps, but less than the headline suggests.** The clean comparison is fine-tuned HERMES vs the *same* network from scratch: +1.9%. With ~312k labelled samples, a supervised GRU already gets most of the way. This is the same "the bar is close" pattern as [[LOBRE]] and [[TickSSM]] 3 vs feature models.
- **The frozen linear probe is almost as good as full fine-tuning** (0.1333 vs 0.1330 volatility). Most of the value is in the representation, which supports frozen-encoder transfer designs ([[Parameter-Efficient Fine-tuning]]).
- **Domain-specific beats generic, zero-shot.** Fine-tuned HERMES beats the zero-shot time-series foundation models in Table A5 by +7.5% to +84.8% on volatility; Kronos (a foundation model for financial candlestick data) is the furthest behind. For the thesis: a generic TS foundation model is not a free LOB backbone; it needs a trained head at least.
- **Scale-free inputs + a context token** is a concrete answer to the per-asset normalisation question: normalise inside each window (invariance), then hand back the removed scale through a few daily scalars. It's the bar-level cousin of [[RelaLOB]]'s spread-relative coordinates.
- **Cross-time, not cross-market.** Pre-training ends Dec 2023 and testing runs Jul 2025 – Nov 2026, so there's a 1.5-year gap with no measured decay. But it's US-only, liquid-only, and there's no unseen-ticker or cross-venue test.

## Limitations
- Not LOB data: one-minute bars only. DeepLOB and TABL are fed bars, so the "DeepLOB" baseline is not DeepLOB on order books.
- Single market (US), liquid stocks only (monthly top 500), regular hours.
- No analysis by liquidity tier, no unseen-ticker test, and no time-decay analysis across the 17-month test period (one pooled average).
- Gains over strong baselines are small (≈ 2%), and the rest-of-day volatility gain isn't significant.
- Forecast error only; no trading, slippage or cost evaluation. Errors are largest on market-wide stress days.
- Two places where the text and tables disagree (flagged from my reading, check in the PDF): Sec. 4.1 says the forecast head has lower volume error than fine-tuning, but Table 6 shows 0.3535 vs 0.3515; Sec. 4.3 says the Chronos-2 five-session head beats HERMES on volume with all samples, but Table A4 shows 0.3600 vs 0.3515.
- Prices aren't dividend-adjusted. The paper includes an AI-use statement.

## 💭 Agent take
- **Useful mostly as a method template, not as a LOB result.** The comparison grid is what the thesis needs for LOB data: same network from scratch, random frozen encoder, frozen linear probe, fine-tune, reuse of pre-trained heads, generic FM zero-shot and with heads, and a classical baseline (HAR). The **random-encoder row** is a cheap control I haven't seen in the LOB papers in the brain: it separates "architecture + head" from "what pre-training learned".
- **The low-data flip is the interesting bit.** With 10k samples, reusing the pre-trained forecast head wins and fine-tuning falls behind generic-FM heads on volume. That's another data point for the "adaptation budget" gap: the right adaptation method depends on how many target labels you have.
- **Depth doesn't help, data length doesn't help:** 3 layers ≈ 12 layers, 10 epochs ≈ 25. Like TickSSM's 3.54M parameters, it hints that market foundation models are data-limited by signal, not capacity. Worth keeping in mind before planning a big LOB model.
- **Volatility and volume again, not direction.** HERMES, TickSSM 3 and RelaLOB's "move vs no-move" all find the transferable signal in activity/volatility. The brain now has three independent papers pointing there.
- **Possible follow-up for Christon:** HERMES' recipe (scale-free window + context token + multi-horizon quantile pre-training) could be applied to LOB snapshots directly. Iosifidis's group also has LOB message models (LOBERT, LOBRE), so a LOB version may already be in the works.

## Links
Concepts: [[HERMES]] · [[Time-Series Foundation Model]] · [[Pre-training and Fine-tuning]] · [[Feature Normalisation]] · [[Realized Volatility]] · [[Probabilistic Forecasting]] · [[Attention Mechanism]] · [[DeepLOB]] · [[Parameter-Efficient Fine-tuning]] · [[Universal Model]] · [[Non-Stationarity]] · [[Transfer Learning]]
Related papers: [[2026-12-21_linna_lobre-transferable-lob-representations]] (same research circle; frozen pre-trained LOB encoder, also small gains over strong baselines) · [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] (small market foundation model; volatility transfers, direction doesn't) · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (scale-invariant inputs for LOBs) · [[2026-12-02_zhang_deeplob]] (adapted as a baseline here) · [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]] (Iosifidis co-authored FI-2010)
Maps: [[Transfer Learning MOC]] · [[LOB Prediction MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Would you include a generic time-series foundation model (TimesFM / Chronos-2, zero-shot and with a linear head) as a baseline row in your LOB transfer experiments, or keep baselines LOB-specific?
2. HERMES gains only +1.9% over the same network from scratch with ~312k labels, but the ranking changes with 10k. Should the thesis report every transfer result as a curve over target label budget rather than one number?

## ✍️ Blog angle
"Do markets need their own foundation model?" A small 2.4M-parameter Transformer trained only on minute bars beats Chronos, TimesFM and Kronos at intraday volatility, yet beats itself-from-scratch by just 2%. What that says about where the value of pre-training really sits, and what it means for order book models.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
