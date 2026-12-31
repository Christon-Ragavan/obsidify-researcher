---
type: concept
aliases: [SSM, state-space model, selective state-space model, Mamba, S4]
tags: [concept, model]
---
# State Space Model

## Definition
A sequence model that carries a fixed-size hidden state forward with a learned linear recurrence (discretised from a continuous-time system) and reads outputs from it. "Selective" SSMs such as Mamba make the recurrence depend on the input. Training can be parallelised as a scan; inference is O(1) per step with constant memory, unlike attention, whose cost grows with context length.

## Why it matters for LOB / transfer learning
Order-book and trade data are long, irregular event streams. An SSM can take the time gap between events into its discretisation (continuous time) and stream tick by tick at low latency, which makes it a natural backbone for LOB foundation models that are pre-trained on long histories and then reused on new assets.

## Papers
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: [[TickSSM]] 3 uses 6 selective SSM blocks (d_model 216, d_state 16) with Δt-conditioned discretisation, a 192 KB streaming state and a fused Triton scan (34.21× faster than the reference).
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: [[TickSSM]] 4 replaces the selective block with a **Bounded-Drive Oscillatory ZOH** block: real decay modes plus damped 2 × 2 rotating (complex) modes, each driven through tanh so the state is provably bounded (|s| ≤ 1, ‖z‖ ≤ √2). Peak state on unseen assets falls 9.63 → 0.96; removing the complex modes costs 357 bps and worsens QLIKE (.378 → .601).

## Related concepts
[[TickSSM]] · [[LSTM]] · [[Attention Mechanism]] · [[Pre-training and Fine-tuning]] · [[Long Memory]]
