---
type: weekly-synthesis
week: 2026-W50
dates: 2026-12-07 to 2026-12-13
tags: [daily, weekly]
---
# Week 2026-50 synthesis (7–13 Dec)

A quiet week for reading: **no new paper notes**. The reading queue ran out after Cont et al. (6 Dec), and no paper in the 14-day windows scored ≥ 3.
But it was a big week for `main`: Christon merged all six classics from week 49, so the brain he sees in Obsidian caught up with what the agent built.
Daily logs: [[2026-12-09]] · [[2026-12-10]] · [[2026-12-11]] · [[2026-12-12]] · [[2026-12-13]] (no runs logged on 7–8 Dec). Last week: [[week-2026-49-synthesis]].

| Day | What happened |
|---|---|
| Mon 7 | No run logged |
| Tue 8 | PRs #25–#28 (DeepLOB, FI-2010, LOBCAST, TransLOB) and the chain-repair rulebook (#30) merged |
| Wed 9 | PR #29 (Cont et al. 2014) merged after a chain repair; no paper; 2611.08701 added to suggestions |
| Thu 10 | No paper |
| Fri 11 | No paper; 2610.25604 added to suggestions |
| Sat 12 | No paper |
| Sun 13 | No paper; SSRN 6424798 added to suggestions |

## Themes of the week
1. **The field's newest LOB work is about pre-training, but it's just outside the window.** Every day the searches returned the same October–November papers: an order-flow foundation model with fine-tuning (Shabashev, 2611.14117), two studies of what LOB foundation models learn (2610.28753, 2610.20104), and adversarial post-training of a pre-trained LOB generator (Bismuth et al., 2610.25604). Theme 4 from last week ("pre-training is proposed but untested") is still open in the brain only because the 14-day rule and the empty queue keep these papers out.
2. **Zero-shot transfer is being tested, but mostly for decisions, not prediction.** The clearest cross-asset tests seen this week are for execution (Tran & Yu, 2611.08701: one RL policy on 954 Nasdaq stocks, tested unchanged on unseen stocks, later years, crypto and IEX) and market making (Asadulaev, 2605.21707, BTCUSDT). That's a hint for the thesis: a *prediction* paper with the same protocol (held-out stocks, later years, another venue) would fill a visible gap. 💭 Agent take, from abstracts and one skim only.
3. **New this week: an explicit transfer-learning paper on order book forecasting.** Mejia Becerra, Peters & Hu (SSRN 6424798) split the model into a deep backbone (CNN-LSTM on market-by-order events) and a light econometric adapter (ARMAX-GARCH-DeepLOB). That backbone + adapter split is the same pattern as [[Pre-training and Fine-tuning]], applied with an econometric head. Not read yet; details are from its code repo.
4. **What December's new submissions look like.** The q-fin.TR listings for 7–11 Dec had one LOB paper (fill timing, 2612.12087), plus execution, RFQ inventory and Hawkes-calibration work. LOB *prediction* with a transfer angle is rare enough that a strict 14-day window will often come up empty.

## How the brain changed
- **On `main`:** 0 → 6 paper notes and 8 → 27 concepts, now that #24–#29 are merged. All three MOCs, [[Research Gaps]] (23 gaps) and the canvas (41 nodes, 110 edges) are now live in Obsidian.
- **This week's PRs:** no new papers, concepts, gaps or canvas changes. Five daily logs (#31, #32, #34, #35, today) and this synthesis.
- **Reading queue:** still empty. "Agent suggestions" grew from 3 to 6 (2611.08701, 2610.25604 and SSRN 6424798 added).
- **Status:** all 6 paper notes are still `to-read`, so there are no blog drafts yet.

## Top 3 open questions
1. **Does pre-training close the transfer gap?** Carried over from last week. Still the thesis's central question, and still without a single pre-trained LOB model in the brain. Reading 2611.14117 would give the first data point. ([[2026-12-05_wallbridge_transformers-for-limit-order-books]] · [[2026-12-04_prata_lob-based-deep-learning-benchmark]] · [[2026-12-01_sirignano_universal-features-of-price-formation]])
2. **Backbone + adapter: which part should be shared across assets?** If the deep feature extractor transfers and only a small adapter is fitted per asset (as Mejia Becerra et al. propose), how small can the adapter be? Is per-asset normalisation already a "zero-parameter adapter"? This links last week's normalisation gap to a concrete architecture. ([[2026-12-02_zhang_deeplob]] · [[2026-12-06_cont_price-impact-of-order-book-events]])
3. **Can prediction borrow the execution literature's transfer protocol?** Held-out stocks, later years, and a different venue, all with the model frozen, as in 2611.08701. No prediction paper in the brain uses all three splits. ([[2026-12-01_sirignano_universal-features-of-price-formation]] · [[2026-12-04_prata_lob-based-deep-learning-benchmark]])

## 💭 Suggested blog topic
**"From universal features to foundation models: ten years of 'one model for every stock'."** Start with the linear OFI ÷ depth rule (Cont et al. 2014), then the 2019 universal LSTM and DeepLOB's zero-shot test, then the benchmark reality check (FI-2010 can't test transfer; LOBCAST's −20 F1). End with this autumn's turn to pre-trained LOB models and backbone + adapter designs, and ask what a fair test of them would look like. It draws on all six read papers, and it's a natural post to write once one of the foundation-model suggestions is read.

## Next week
- Christon: move one suggestion into the [[reading_queue]] (2611.14117 or SSRN 6424798) so the daily run can restart the streak.
- Christon: set `status: read` on any classic you've read, so the first blog draft can be written.
- Merge order: PRs #31 → #32 → #34 → #35 → today's are stacked; merging with "Create a merge commit" avoids chain repairs.
