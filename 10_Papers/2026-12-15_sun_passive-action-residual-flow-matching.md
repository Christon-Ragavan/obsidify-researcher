---
type: paper
title: "Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation"
authors: [Ximan Sun, Yanhui Ren, Zhipeng Cao]
year: 2026
venue: "arXiv preprint, 12 Dec 2026 (cs.LG, q-fin.TR)"
arxiv_id: "2612.19711"
url: "https://arxiv.org/abs/2612.19711"
date_added: 2026-12-15
read_depth: abstract
relevance: 3
tl_angle: pretraining
status: to-read
tags: [paper, lob-simulation, flow-matching, adapter, fi-2010, abides]
---
# Passive-Action Residual Flow Matching for Agent-Responsive Limit Order Book Simulation

🆕 New paper, submitted 12 Dec 2026 (inside the 14-day window).
⚠️ **Abstract only.** arxiv.org (abstract and PDF) didn't load from here, so this note is built from the abstract and metadata as shown on an arXiv mirror (arcxiv.org). The mirror's page header lists three authors (Sun, Ren, Cao) but its metadata names only Zhipeng Cao, so check the author list on arXiv. No affiliations, method details, baselines or tables were reachable. Everything under "Method" and "Results" comes from the abstract.
✅ **Checked on 18 Dec against arXiv's q-fin.TR listing (11–17 Dec):** the entry for 2612.19711 names all three authors, Ximan Sun, Yanhui Ren and Zhipeng Cao, so the author list above is right. The abstract page and PDF were still rate-limited, so `read_depth` stays `abstract`.

## TL;DR
PAR-FM is a flow-matching LOB simulator split into two parts: a **passive** generator for the no-action market path and a gated **action residual** for how the market reacts to an agent's order. To support new order sizes, only the residual "adapter" is updated and the pre-trained passive part stays frozen.
In ABIDES, adapter-only updating is slightly less accurate than fully updating a joint model (new-action MAE 0.4788 vs 0.4707), but it leaves no-action behaviour untouched (drift 0 vs 0.3236).

## Problem
A LOB simulator is often calibrated on "no-action" market dynamics first. Later it has to answer "what if my agent sends a market order of a size it has never seen?" Retraining the whole generator for each new order size risks changing the calibrated passive dynamics. The paper asks how to add new action responses without breaking what the simulator already does well.

## Method
(From the abstract only.)
- **Two outputs from one history and one noise draw:** a stochastic no-action trajectory, plus an action-dependent deviation from it. The simulated path with an action is "passive path + residual".
- **Action gate:** a gate lets the response (residual) component be updated while the passive generator stays fixed.
- **Generative model:** conditional [[Flow Matching]].
- **Adaptation:** models are pre-trained, then adapted to four unseen market-order sizes. The paper compares updating only the PAR-FM adapter against fully updating a joint conditional flow model (one network for passive and action dynamics together).

## Data & setup
- **[[ABIDES]]** (agent-based market simulator): the main test. Paired simulator outcomes give a ground-truth response for each action, so the predicted response can be scored directly.
- **Adaptation budgets:** three budgets; the headline uses 128 adaptation contexts. A separate label-fraction study varies supervision from 1% to 25% (and possibly beyond; the abstract names 1–25%).
- **Public data:** LOBench-derived snapshots and [[FI-2010]]. Used to check passive fidelity and to train action responses "under prescribed behavioural constraints". The abstract calls these results diagnostics, not the main measure of response accuracy.
- Asset, horizon, metric definitions and train/test splits: not stated in the abstract.

## Results
All numbers from the abstract (ABIDES, normalised mean absolute error on the new actions):

| Model, 128 adaptation contexts | New-action MAE | No-action drift |
|---|---|---|
| PAR-FM, adapter-only update | 0.4788 | 0 |
| Joint conditional flow, full update | 0.4707 | 0.3236 |

- PAR-FM cuts its own pre-adaptation error by **10.7–13.7%** across the three adaptation budgets.
- In the label-fraction study, the **joint model has lower error at 1–25% supervision**.
- No numbers are given in the abstract for the FI-2010 / LOBench diagnostics.

## Transfer-learning relevance
- **A clean frozen-backbone + adapter design for LOB models.** The passive generator plays the role of a pre-trained backbone; the gated residual is a small task-specific module. That is the same pattern as [[Parameter-Efficient Fine-tuning]] in foundation models, applied to order books. See [[Pre-training and Fine-tuning]].
- **It measures the cost of adaptation on the source task, which LOB transfer papers rarely do.** "No-action drift" is how much the old behaviour changes after adapting to the new task, which is [[Catastrophic Forgetting]] in other words. Full updating wins slightly on the new task but moves the old one a lot (0.3236). For a multi-asset model fine-tuned on a new stock, the analogue would be: how much worse does it get on the source stocks?
- **Adaptation-budget reporting.** Error vs number of adaptation contexts (three budgets) and vs label fraction is the kind of curve a cross-asset fine-tuning chapter needs ("how many days of the new stock do I need?").
- **Not a prediction paper, and not cross-asset.** The shift is a new action size inside one simulator, not a new stock, venue or period. The transfer value is the design and the evaluation protocol, not the result itself.

## Limitations
- Read from the abstract only (via a mirror). Architecture, baselines other than the joint model, number of seeds and error bars are unknown.
- Response accuracy is measured only inside ABIDES, where ground-truth counterfactuals exist. On real data (FI-2010, LOBench) the results are diagnostics under imposed constraints, so real-market response accuracy isn't established.
- The "new task" is narrow: four unseen market-order sizes.
- In the low-label regime (1–25% supervision) the joint model is better, so the adapter's advantage is preserving passive behaviour, not accuracy.

## 💭 Agent take
- **The trade-off is the interesting part, not the win.** Adapter-only loses 0.008 MAE (≈ 1.7% relative) and keeps the passive model exactly intact. For a thesis on LOB transfer, I'd frame this as a two-axis result: target gain vs source drift. Most LOB transfer papers in the brain report only the first axis ([[2026-12-02_zhang_deeplob]], [[2026-12-01_sirignano_universal-features-of-price-formation]]).
- **"Zero drift" is by construction.** If the passive generator is frozen and the gate closes for no action, drift must be zero. So the comparison really says that full fine-tuning drifts by 0.3236, not that PAR-FM learned something clever. Still a useful number.
- **The action residual is a learned [[Price Impact]] model.** The deviation caused by a market order of size q is the agent's own impact. Adapting to unseen sizes is asking whether the impact curve extrapolates. [[2026-12-06_cont_price-impact-of-order-book-events]] would predict roughly a depth-scaled response, which could be a sanity check or a structural prior for the residual. This link is my reading, not something the abstract says.
- **Low-label result cuts the other way.** With little supervision, sharing parameters (joint model) helped. That matches the usual PEFT story only partly: adapters often help *more* in the low-data regime. Worth reading the full text for why.
- **Why read the full paper anyway:** if you ever need a simulator to stress-test a transferred predictor (e.g. "does my model's signal survive my own trades?"), this is the current design for adding agent responses without recalibrating the market.

## Links
Concepts: [[Pre-training and Fine-tuning]] · [[Parameter-Efficient Fine-tuning]] · [[Catastrophic Forgetting]] · [[LOB Simulation]] · [[Flow Matching]] · [[ABIDES]] · [[FI-2010]] · [[Price Impact]] · [[Limit Order Book]]
Related papers: [[2026-12-06_cont_price-impact-of-order-book-events]] (impact of order-book events; a structural reference for the action residual) · [[2026-12-05_wallbridge_transformers-for-limit-order-books]] (from-scratch model, the opposite of pre-train-then-adapt)
Maps: [[Transfer Learning MOC]] · [[LOB Prediction MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. For your cross-asset fine-tuning experiments, do you care about the source stocks after adaptation (one model for all, so drift matters), or only about the new target (so full fine-tuning is fine)?
2. Is a LOB simulator ([[ABIDES]] or a generative one) part of your plan, e.g. to test whether transferred predictors survive their own market impact? If not, this paper is mainly a design reference.

## ✍️ Blog angle
"Adapt without forgetting": a 2026 order-book simulator freezes its market model and learns only a small "reaction" module for new order sizes. It gives up 1.7% accuracy and keeps the old behaviour exactly. What would the same trade-off look like for a LOB predictor moved to a new stock?

## My notes
<!-- Christon writes here. Agent never edits this section. -->
