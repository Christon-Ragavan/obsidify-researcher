---
type: paper
title: "Online Queue-Position Estimation from Level-2 Order Books Using Level-3 Supervision"
authors: [Nick Firoozye, Philip Treleaven]
year: 2026
venue: "arXiv preprint, 22 Dec 2026 (q-fin.TR)"
arxiv_id: "2612.36065"
url: "https://arxiv.org/abs/2612.36065"
date_added: 2026-12-25
read_depth: full
relevance: 3
tl_angle: cross-asset
status: to-read
tags: [paper, queue-position, level-2, level-3, imitation-learning, dagger, nasdaq, lobster, cme-futures, cross-asset, cross-asset-class, conflation, execution]
---
# Online Queue-Position Estimation from Level-2 Order Books Using Level-3 Supervision

🆕 New paper, arXiv 2612.36065v1, submitted 22 Dec 2026 (inside the 14-day window). Authors: Nick Firoozye and Philip Treleaven (Computer Science / Financial Computing, UCL).
⚠️ **Not price prediction.** The task is estimating how much volume sits *ahead* of your resting limit order (execution), not forecasting the mid-price. It's in the brain because it has two clean **zero-shot transfer tests on real order book data**: one stock (AAPL) → 71 US stocks, and US equities (2026) → CME E-mini S&P 500 futures (2025). It's also a working recipe for using **Level-3 data as labels for a Level-2 model**.
⚠️ **How it was read:** full PDF (stored copy retrieved 23 Dec), read through a fetch tool that summarises the page, in two passes. Numbers below are from those passes; check them against Tables 2, 7, 9 and 10 before quoting.

## TL;DR
On Level-2 (aggregated) feeds you can't see whether a cancellation came from ahead of your order or behind it. The paper trains a tiny O(1) online estimator with exact Level-3 queue positions as labels (DAgger, 3 passes). It cuts median position error across 71 Nasdaq stocks from 6.57% (best fixed rule) to 2.98%, and a model trained on AAPL alone transfers to the other stocks and to E-mini futures unchanged.

## Problem
A passive limit order fills only after the volume ahead of it at its price level clears. A Level-3 (order-by-order) feed shows that exactly; a Level-2 feed only shows the total size per level, so each cancellation at your price is ambiguous. Execution systems on L2 feeds use fixed rules (pessimistic: every cancel is behind you; proportional; optimistic). The paper treats L2 queue tracking as an **online estimation problem** and uses L3 data **offline** as ground truth to learn it.

## Method
- **Estimator (Sec. 4.1):** one scalar Â_t per resting order plus a 32-slot ring buffer of recent add sizes. On joining, Â_0 = the queue size before you. Adds go into the buffer. Visible trades subtract ϕ·d. An ambiguous cancel of size d subtracts p_θ(f_t)·d, where p_θ is the learned probability that the cancel came from ahead; a matching size is popped from the buffer. Â_t is clamped to [0, max(0, Q_after − s)]. Constant cost per event.
- **Eleven cancel features (Appendix A):** fraction ahead, size match, pending-add fraction, relative cancel size, log queue length, distance from best quote, age since join, BBO imbalance, spread, log own size, round-lot indicator. All computable from L2 ([[Handcrafted LOB Features]] for a microstructure sub-task).
- **Models:** fixed rules (Pessimistic θ=0, ϕ=1; Trade-through θ=0, ϕ=0; Proportional; Power; Log; Optimistic) vs learned p_θ: a 108-cell lookup table, logistic regression, logistic with 64 random Fourier features, and a 16-unit MLP.
- **Training (Sec. 4.2):** [[DAgger]] (Ross et al., 2011), 3 passes, starting from a proportional-rule rollout. The paper's reason: Â_t depends on the estimator's own past outputs, so training only on the true queue A_t "compounds errors during live rollout". An **impact-weighted** variant weights each sample by d / max(1, Q − s), i.e. by how much the cancel moves your position.
- **Labels:** at each event at the probe's price: the L2 state, the exact L3 volume ahead A_t, and a binary "came from ahead" label per cancel or trade ([[Level-3 Order Book Data]] as supervision).

## Data & setup
- **Probes:** 1 in 5 real limit orders (by order ID) submitted 09:30–16:00 within the top 5 levels on their side; censored when they leave the visible window. Each probe is tracked as if it were your own order.
- **AAPL, full depth (L0):** 3–7 Aug 2026; 988,914 probes and 2,771,816 cancels. Out-of-sample test on 6–7 Aug: 332,590 probes, 840,044 cancels, 24.7% of cancels ahead.
- **71-stock panel:** [[LOBSTER]] Nasdaq, 10 levels (L10), Mar–Jun 2026, 30 days per stock (72 evaluated, EXAS dropped for having only 16 days). Grouped by tick regime: large (n = 27), mid (n = 16), small (n = 28).
- **Futures:** CME E-mini S&P 500 (ES), Databento market-by-order, 3 Mar 2025: 64,632 probes, ~960k cancels, 12% of cancels ahead, ϕ = 0.98.
- **Metric:** position error |Â − A| / (Q − s), i.e. absolute error relative to the depth ahead of your own size. Also Brier score of p_θ.

## Results
**AAPL, full depth, 2-day test (Table 2), mean position error:**

| Estimator | Error |
|---|---|
| Optimistic rule | 12.6% |
| Proportional rule | 10.2% |
| Pessimistic rule | 7.2% |
| Lookup table (108 cells) | 3.9% |
| Logistic regression | 3.1% |
| MLP (16 units) | 2.8% (Brier 0.018) |

- **Size match is the signal (Table 3):** dropping the size-match feature raises error by +3.6 pp on AAPL, +1.8 pp on ES and +2.8 pp on BAC. A two-constant size-match rule matches the 2-pass MLP on AAPL (3.12%). Mechanism: a cancel whose size equals a recent add behind you is probably fleeting liquidity behind you, not volume ahead.
- **Latency (Table 4, OCaml, one core):** per model call 57 ns (lookup), 73 ns (logistic), 307 ns (MLP), 3,911 ns (logistic + RFF).
- **71-stock panel, median position error (Table 7):**

| Regime | n | Pessimistic | Own MLP | AAPL MLP (zero-shot) |
|---|---|---|---|---|
| Large tick | 27 | 8.07% | 4.80% | 4.61% |
| Mid tick | 16 | 6.72% | 3.70% | 3.65% |
| Small tick | 28 | 4.65% | 1.89% | 1.63% |
| All | 71 | 6.57% | 3.64% | 3.47% |

  Other rows (all stocks): size-match rule 4.50%, pooled Own MLP 3.91%, **impact-weighted MLP 2.98%**. Median interior Brier 0.0550.
- **What makes a stock hard (Table 8):** the strongest correlates of Own-MLP error are the share of non-FIFO trades (r = −0.737) and the share of cancels from ahead (r = −0.716).
- **Equities → futures (Table 9):** the AAPL logistic model, unchanged, gets 5.2% mean error on ES, the same as an MLP trained on ES. Pessimistic rule 8.2%; a tuned power-law baseline 5.7%.
- **Feed granularity (Tables 10–12):** fed conflated snapshots instead of every event, the event-trained AAPL MLP's median error across the 71 L10 stocks rises from 2.58% (0 ms) to 7.83% (1 ms), 10.18% (10 ms) and 13.29% (100 ms). Retraining on conflated data ("conflation-native") helps mainly on BAC (deep, large-tick book).
- **Downstream execution:** replaying probes under a passive-or-cross rule shows little difference between models, because about 90% of probes are cancelled by their owners before the decision fires. No economic result yet.
- **Code / data release:** not stated.

## Transfer-learning relevance
- **Single-source zero-shot transfer beats per-target training.** The AAPL-trained MLP (3.47% median) beats each stock's own MLP (3.64%) and the pooled own model (3.91%), matching or beating Own MLP on 50 of 71 stocks, in every tick regime. A rich source (full depth, ~1M probes) beat in-domain training on 30 days of L10 data. The brain's first case where a **one-asset source** out-transfers target-trained models ([[Universal Model]] usually means pooling many).
- **Cross-asset-class and cross-year together.** AAPL logistic → ES futures, unchanged, ties an ES-trained MLP (5.2% vs 5.2%), across asset class (equity → index future), venue (Nasdaq → CME), data vendor (LOBSTER → Databento) and year (2026 → 2025). The authors attribute the transfer to the size-match signal but give no mechanism for *why* AAPL works so well.
- **Why it transfers (agent reading):** the features are relative and scale-free (fractions, size match, log sizes, distance in levels), and the target is a probability, not a price. This is the same design pattern as [[RelaLOB]]'s spread-relative inputs and [[HERMES]]' scale-free window: express the input in units the venue doesn't set.
- **Where transfer gets harder: large-tick books** (4.61% vs 1.63% for small-tick) and books with non-FIFO trades. Fits the existing gap that liquidity / tick size is where cross-asset transfer breaks.
- **Feed granularity is a domain shift.** Moving from event-by-event to 100 ms snapshots multiplies error by about 5 (2.58% → 13.29%). For LOB prediction, sources differ in exactly this way (FI-2010 every 10 events, SSE 3-second snapshots, LOBSTER event-by-event), and nobody in the brain has measured it as a transfer gap.
- **L3 → L2 supervision is a transfer recipe in its own right:** learn on a venue/period with order-level data, deploy on aggregated data. It speaks to the brain's open question of whether message-level models can serve venues that publish only Level-2 data.

## Limitations
- Execution task, not price prediction; no trading or cost result (the replay can't separate models because most probes are cancelled by their owners first).
- One day of ES data, which the paper calls an "initial point". AAPL full depth is 5 days.
- Probes are real orders followed in replay, not synthetic orders inside a matching engine; feed latency is not modelled (left to future work).
- L10 truncation creates spurious non-FIFO trades when the daily range exceeds visible depth; the authors think about two-thirds of the low ϕ in large-tick L10 data is that artefact.
- Some figures differ between sections, which the paper acknowledges for 2.4% (Table 4, single day) vs 2.8% (Table 2). I also noticed the AAPL MLP's 0 ms median in Table 10 (2.58%) differs from its Table 7 median (3.47%) for what looks like the same 71 stocks; the setups may differ (not checked).
- No code or data release stated. AI-assistance disclosure: exploration, scripting and a first draft used one LLM and editing another; the authors say they verified all code, data and claims.

## 💭 Agent take
- **The transfer result is the strongest zero-shot result in the brain, but on an easy-to-transfer target.** "Did this cancel come from ahead of me?" is mostly mechanical (sizes, ages, FIFO rules), so it should be more universal than price direction. Still, the pattern (relative features + small model + one rich source → works everywhere, harder on large-tick books) is a useful sanity check for LOB transfer work: if a feature set doesn't transfer on a mechanical task, it won't on prediction.
- **Source quality may beat source quantity.** AAPL full depth (~1M probes, every level) beat each stock's own L10 model. For the thesis's "how many source assets?" question, this adds a third axis: how *good* is the source data (depth, granularity, volume of events)? Worth a sentence in any source-selection experiment.
- **DAgger is relevant beyond this task.** Any LOB model that feeds its own outputs back in (a recursive state estimate, autoregressive simulation, multi-step forecasting) has the same train/rollout mismatch. Teacher-forced training of LOB generators is the obvious place it could matter.
- **Conflation result is a practical warning for cross-venue experiments:** match the sampling cadence of source and target, or test the sensitivity explicitly, before blaming "domain shift" on the market.
- **Possible use for Christon:** queue-position estimates (or the cancel-from-ahead probability) could be an extra input channel for an L2 mid-price model, giving it a learned summary of hidden queue structure that is trained with L3 labels but usable on L2-only venues. Speculative; no paper in the brain tests it.

## Links
Concepts: [[Queue Position]] · [[DAgger]] · [[Level-3 Order Book Data]] · [[Limit Order Book]] · [[LOBSTER]] · [[Universal Model]] · [[Handcrafted LOB Features]] · [[Transfer Learning]] · [[Non-Stationarity]]
Related papers: [[2026-12-21_linna_lobre-transferable-lob-representations]] (also Level-3 Nasdaq data, but as model input; here as labels) · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (relative, scale-free inputs for cross-stock transfer) · [[2026-12-01_sirignano_universal-features-of-price-formation]] (pooled universal model; here a single-source one) · [[2026-12-06_cont_price-impact-of-order-book-events]] (queue changes at the best quotes, harder on large-tick stocks)
Maps: [[Transfer Learning MOC]] · [[LOB Prediction MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. An AAPL-only model beat per-stock models on 50 of 71 stocks. In your transfer experiments, would you test "one rich source" against "many pooled sources" as an explicit design choice?
2. Is queue position (or hidden-queue structure from L3 labels) something you'd consider as an auxiliary input or target for mid-price models on L2-only venues?

## ✍️ Blog angle
"Your place in line, learned once." A 16-unit network trained on one stock's order-level data tracks queue position on 71 other stocks and on S&P futures better than hand rules, and often better than models trained on those stocks. What a mechanical microstructure task teaches about which order book features are universal, and where (large-tick books, snapshot feeds) universality breaks.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
