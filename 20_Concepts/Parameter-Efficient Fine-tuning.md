---
type: concept
aliases: [PEFT, adapter, adapters, adapter tuning, LoRA, frozen backbone, residual adapter]
tags: [concept]
---
# Parameter-Efficient Fine-tuning

## Definition
Adapting a pre-trained model to a new task by training only a small set of parameters (an adapter, low-rank updates such as LoRA, or a gated residual branch) while most of the network stays frozen.

## Why it matters for LOB / transfer learning
If one multi-asset LOB backbone is shared across many stocks, a small per-asset or per-regime module could adapt it to a new target cheaply. The frozen backbone keeps its behaviour on the source assets, so there's no [[Catastrophic Forgetting]]. The open question is how much target accuracy that costs compared with full fine-tuning.

## Papers
- [[2026-12-15_sun_passive-action-residual-flow-matching]]: a LOB simulator with a frozen passive generator and a gated action-residual "adapter". Adapter-only updating gives new-action MAE 0.4788 vs 0.4707 for full updating of a joint model, with zero vs 0.3236 drift on no-action behaviour (abstract only).
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: the cheapest end of the spectrum. A session "RunAdapter" keeps backbone and head frozen and only rescales/shifts outputs online once realised targets arrive (e.g. 15 s volatility correlation rises to +0.742). A frozen-state ridge probe is the other light option tested.

## Related concepts
[[Pre-training and Fine-tuning]] · [[Catastrophic Forgetting]] · [[Transfer Learning]] · [[Domain Adaptation]] · [[TickSSM]]
