---
type: weekly-synthesis
week: 2026-W51
dates: 2026-12-14 to 2026-12-20
tags: [daily, weekly]
---
# Week 2026-51 synthesis (14–20 Dec)

The streak restarted: **three new 2612.* papers** went into the brain this week, the first new (non-classic) papers since it began. All three are about moving an order-book model somewhere it wasn't trained, from three different angles: a frozen backbone with an adapter, scale-free inputs, and cross-asset-class pre-training.
Daily logs: [[2026-12-14]] · [[2026-12-15]] · [[2026-12-16]] · [[2026-12-17]] · [[2026-12-18]] · [[2026-12-19]] · [[2026-12-20]]. Last week: [[week-2026-50-synthesis]].

| Day | What happened |
|---|---|
| Mon 14 | No paper |
| Tue 15 | 🆕 [[2026-12-15_sun_passive-action-residual-flow-matching]] (PAR-FM, ★3, abstract only) |
| Wed 16 | 🆕 [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] (RelaLOB, ★4, abstract + tables) |
| Thu 17 | No paper; RelaLOB metadata checked on arXiv |
| Fri 18 | No paper; PAR-FM authors confirmed; SSRN 6424798 details added to suggestions |
| Sat 19 | 🆕 [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] (TickSSM 3, ★4, full text); RelaLOB tables verified |
| Sun 20 | No paper (no weekend arXiv listing); this synthesis |

## Themes of the week
1. **Pre-training finally shows up, and the answer is "it depends on the target".** Last week's top question ("does pre-training close the transfer gap?") got its first data point. TickSSM 3, pre-trained on crypto, Nasdaq, FX and gold trades, is the best model zero-shot only on Polymarket, a venue with no pre-training data (+0.418 vs LightGBM +0.350). On FX and gold a venue-fitted LightGBM leads, and a frozen-state probe usually beats zero-shot. So pre-training looks most useful where the target has little history of its own.
2. **What transfers is *activity*, not *direction*.** RelaLOB's edge, larger on stocks it never trained on, comes mostly from predicting *whether* the mid-price moves. TickSSM 3's zero-shot volatility ranking is strong (RankIC up to +0.809) while return correlations stay ≤ 0.07. Two unrelated papers, one with book depth and one with trades only, point the same way. 💭 Agent take: cross-asset LOB transfer may mostly be transfer of liquidity and quote intensity.
3. **The normalisation question got a first answer.** The gap open since 2 Dec (does per-instrument normalisation drive transfer?) now has evidence: on Shanghai stocks, spread-relative inputs beat z-scores about twice as much on unseen stocks (ΔNLL −0.0352 vs −0.0176). But the Nasdaq cross-stock panel goes the other way, so it isn't settled.
4. **Adaptation has a cost on the source, and almost nobody measures it.** PAR-FM reports both sides: adapter-only updating is slightly worse on the new task (MAE 0.4788 vs 0.4707) but leaves old behaviour untouched (drift 0 vs 0.3236). TickSSM 3's online RunAdapter is the cheapest version of the same idea: freeze everything and only rescale outputs. Neither has been tried on a mid-price direction model moved to a new stock.

## How the brain changed
- **Papers:** 6 → 9 notes (3 new, all `to-read`). Two are still `read_depth: abstract` (PAR-FM; RelaLOB, whose tables are now verified against the PDF).
- **Concepts:** 27 → 38. New: [[Parameter-Efficient Fine-tuning]], [[Catastrophic Forgetting]], [[LOB Simulation]], [[Flow Matching]], [[ABIDES]], [[RelaLOB]], [[Probabilistic Forecasting]], [[Shanghai Stock Exchange]], [[TickSSM]], [[State Space Model]], [[Realized Volatility]].
- **Maps:** new MOC sections for pre-train → adapt, cross-asset-class transfer, generative models & simulators, probabilistic forecasting, and state-space foundation models.
- **[[Research Gaps]]:** 23 → 33 rows (10 new this week).
- **Canvas:** 41 → 55 nodes and 110 → 161 edges.
- **Still pending:** everything above is in open PRs #34–#42 (plus today's). `main` still shows last week's state.

## Top 3 open questions
1. **When does zero-shot beat a cheap model fitted on the target?** TickSSM 3 wins zero-shot only where the target has no pre-training data; elsewhere a probe or a target-fitted LightGBM wins. Vary how much target history is available (days) and compare zero-shot, frozen probe, fine-tune and target-only. This is the experiment that says what LOB pre-training is *for*. ([[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] · [[2026-12-15_sun_passive-action-residual-flow-matching]] · [[2026-12-01_sirignano_universal-features-of-price-formation]])
2. **Should a cross-market LOB model see book depth, and in what coordinates?** Trades-only TickSSM 3 transfers across five asset classes; RelaLOB shows spread-relative depth helps on unseen stocks on one venue. Depth carries venue-specific structure (tick size, queue sizes). Same backbone, with and without depth, raw vs spread-relative, on held-out venues. ([[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] · [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] · [[2026-12-06_cont_price-impact-of-order-book-events]])
3. **Split every transfer gap into an activity part and a direction part.** If only "will it move?" transfers and "which way?" doesn't, that changes what a thesis should claim and which target to pre-train on. ([[2026-12-16_zhang_relative-order-book-mid-price-forecasting]] · [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]] · [[2026-12-02_zhang_deeplob]])

## 💭 Suggested blog topic
**"What actually transfers between order books?"** Three December 2026 papers answer from different sides: RelaLOB (rewrite the book in spread units and unseen stocks get easier), TickSSM 3 (pre-train on four asset classes and volatility transfers but direction barely does), and PAR-FM (freeze the base model and pay a small accuracy price to forget nothing). Tie them to the classic baseline from Cont et al. (OFI ÷ depth, one parameter per stock) and end with the activity-vs-direction split as the honest headline. It needs only papers already in the brain.

## Next week
- Christon: merge the stacked PRs bottom-up (#31 → … → #42 → today) with "Create a merge commit", so the three new papers reach Obsidian.
- Christon: move one suggestion into the [[reading_queue]]. Shabashev (2611.14117) is now the natural companion to TickSSM 3; Mejia Becerra et al. (SSRN 6424798) is the clearest backbone + adapter paper for LOB forecasting.
- Christon: set `status: read` on any paper you've read, so the first blog draft can be written.
- Agent: retry the PAR-FM full text and upgrade it to `read_depth: full` if it loads.
