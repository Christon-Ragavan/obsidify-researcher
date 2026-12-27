---
type: weekly-synthesis
week: 2026-W52
dates: 2026-12-21 to 2026-12-27
tags: [daily, weekly]
---
# Week 2026-52 synthesis (21–27 Dec)

A holiday week, but **three new 2612.* papers** still went into the brain, including the closest match to the PhD so far ([[LOBRE]], ★5). This week's theme is controls. Each paper compares a pre-trained or transferred model against a cheap baseline: a GBDT on features, the same network from scratch, a random frozen encoder, or a per-stock model. The gains over those baselines are real but small.
Daily logs: [[2026-12-21]] · [[2026-12-22]] · [[2026-12-23]] · [[2026-12-24]] · [[2026-12-25]] · [[2026-12-26]] · [[2026-12-27]]. Last week: [[week-2026-51-synthesis]].

| Day | What happened |
|---|---|
| Mon 21 | 🆕 [[2026-12-21_linna_lobre-transferable-lob-representations]] (LOBRE, ★5, abstract only) |
| Tue 22 | No paper (21–22 Dec listings not reached) |
| Wed 23 | No paper |
| Thu 24 | 🆕 [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]] (HERMES, ★3, full text; minute bars, not LOB) |
| Fri 25 | 🆕 [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]] (queue position, ★3, full text; execution, not prediction) |
| Sat 26 | No paper; LOBRE full text rate-limited |
| Sun 27 | No paper (no weekend arXiv listing, arxiv.org rate-limited); this synthesis |

## Themes of the week
1. **The honest baseline is cheap, and pre-training only just clears it.** According to its abstract, frozen LOBRE beats the same transformer trained from scratch by +0.049 Macro-F1, but only *matches* gradient-boosted trees on 28 hand-crafted features. HERMES beats every supervised baseline and every generic time-series foundation model on next-hour volatility and volume, but only by about 2% over the same network from scratch. Last week TickSSM 3 lost to a venue-fitted LightGBM on FX and gold. 💭 Agent take: three papers in a row say a thesis transfer table needs a "GBDT on features" row and a "same network from scratch" row, not just a DeepLOB row.
2. **The pre-training objective matters more than the architecture or its size.** In LOBRE, masked message modelling alone leaves the pooled vector untrained, so a frozen probe on it is no better than training from scratch. Adding a "forecast future order-flow aggregates" objective (AAF) fixes that (+0.055 mean Macro-F1). In HERMES, 3 layers ≈ 12 layers and 10 epochs ≈ 25. So the target you pre-train on decides what you get, and the size of the model hardly matters. This also supports the open gap on OFI as a pre-training target.
3. **Level-3 data is becoming a training-time luxury.** LOBRE needs Nasdaq Level-3 messages as input. The queue-position paper uses Level-3 only as *labels*, to train a tiny estimator that then runs on Level-2 feeds and transfers zero-shot from AAPL to 71 stocks (beating per-stock models on 50 of 71) and to CME E-mini futures. That second pattern (rich data offline, poor data online) is a transfer setting the brain hadn't named before: **data tier**.
4. **Activity transfers, again.** HERMES' wins are on volatility and volume, and the queue-position task is mechanical. Together with RelaLOB and TickSSM 3 from last week, four papers now find the transferable signal in activity, liquidity and mechanics rather than in price direction.
5. **A new hidden domain shift: sampling cadence.** The queue model's median error goes from 2.58% (event by event) to 13.29% on 100 ms snapshots. When source and target differ in sampling cadence, a cross-venue experiment can mistake that for a market effect.

## How the brain changed
- **Papers:** 9 → 12 notes (3 new, all `to-read`). LOBRE is still `read_depth: abstract` (arXiv full text blocked by rate limits on 21, 26 and 27 Dec).
- **Concepts:** 38 → 44. New: [[LOBRE]], [[Level-3 Order Book Data]], [[HERMES]], [[Time-Series Foundation Model]], [[Queue Position]], [[DAgger]].
- **Maps:** new [[Transfer Learning MOC]] sections for pre-train → frozen encoder, pre-train → probe / fine-tune / reuse head, and cross-feed-granularity; new transfer setting "data tier"; new "Execution-side estimation" section in [[LOB Prediction MOC]]; CME E-mini added to [[Datasets & Benchmarks MOC]].
- **[[Research Gaps]]:** 33 → 40 rows (7 new: frozen-representation objectives, Level-3 → Level-2 transfer, generic TSFMs as LOB backbones, scale-free window + context token, why bigger market models don't help, sampling cadence, Level-3 labels as auxiliary targets), plus new evidence on several older rows.
- **Canvas:** 55 → 64 nodes and 161 → 209 edges.
- **Still pending:** everything above is in open PRs #43–#49 (plus today's). `main` still shows the state of 9 Dec.

## Top 3 open questions
1. **Which pre-training target gives a frozen LOB representation worth probing: masked messages, aggregate order-flow forecasts (AAF), or depth-scaled OFI?** LOBRE shows the choice can make or break a frozen probe. Same encoder, same data, three objectives, frozen probe on mid-price direction for held-out stocks. ([[2026-12-21_linna_lobre-transferable-lob-representations]] · [[2026-12-06_cont_price-impact-of-order-book-events]] · [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]])
2. **Does pre-training ever clearly beat a GBDT on hand-crafted features, and at what label budget?** LOBRE's frozen encoder ties the GBDT; HERMES' gain over from-scratch is about 2%; TickSSM 3 loses to LightGBM where the target has its own history. Plot all of them against days of target labels (1, 15, 60…) and see where the curves cross. ([[2026-12-21_linna_lobre-transferable-lob-representations]] · [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]] · [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]])
3. **Can a Level-3-trained model serve Level-2-only venues?** Either distil a message-level encoder (LOBRE) into a snapshot model, or use Level-3 labels as auxiliary targets for a Level-2 model (as the queue paper does). Keep the sampling cadence matched, or the cadence shift will be confused with the venue shift. ([[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]] · [[2026-12-21_linna_lobre-transferable-lob-representations]] · [[2026-12-02_zhang_deeplob]])

## 💭 Suggested blog topic
**"The three baselines every LOB foundation-model paper should report."** Use this month's papers to argue for a standard control set: (a) the same network from scratch (LOBRE +0.049, HERMES ≈ 2%), (b) a random frozen encoder with a trained head (HERMES' cheap control that separates architecture from what pre-training learned), and (c) a GBDT on hand-crafted features (LOBRE ties it; TickSSM 3 loses to it on FX and gold). Close with the objective lesson from LOBRE (what you pre-train on matters more than the model) and the queue paper's reminder to match sampling cadence. It needs only papers already in the brain.

## Next week
- Christon: merge the stacked PRs bottom-up (#31 → … → #49 → today) with "Create a merge commit", so the six December papers reach Obsidian.
- Christon: move one suggestion into the [[reading_queue]]. LOBERT (2511.12563) is the natural companion to LOBRE; Shabashev (2611.14117) to TickSSM 3.
- Christon: set `status: read` on any paper you've read, so the first blog draft can be written. LOBRE is the one most worth the time.
- Agent: retry the LOBRE full text and upgrade it to `read_depth: full` if it loads; rule 2612.30145 (NuFormer 2.0) in or out.
