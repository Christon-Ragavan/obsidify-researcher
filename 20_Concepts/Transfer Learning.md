---
type: concept
aliases: [TL]
tags: [concept]
---
# Transfer Learning

## Definition
Reusing knowledge learned on a source task or domain to improve learning on a different target task or domain.

## Why it matters for LOB / transfer learning
The core of the thesis. Questions: does a model trained on one stock, market or period work on another? What has to be retrained?

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: cross-asset transfer without fine-tuning. A pooled model works on stocks it never saw and stays accurate out of sample in time.
- [[2026-12-02_zhang_deeplob]]: explicit "transfer learning" test on the LSE. 5 source stocks → 5 unseen target stocks, zero-shot; the gap shrinks from −1.55 to −0.06 accuracy points as the horizon grows. No target-trained baseline.
- [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: tests whether model *rankings* transfer from FI-2010 to new Nasdaq data, retraining each model (no weight transfer). They mostly don't: F1 spread shrinks from ≈ 40 points to ≈ 8. Stocks are pooled, so no cross-asset test.
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: cross-asset-class zero-shot transfer of a pre-trained order-flow model (crypto, equities, FX, gold → unseen coin, Polymarket). Volatility and activity transfer (RankIC up to +0.809); return direction hardly does (≤ 0.07).
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: frozen self-supervised LOB encoder transferred to held-out assets, other sectors and a period six months later with 1–15 days of labels (abstract only).

## Related concepts
[[Domain Adaptation]] · [[Pre-training and Fine-tuning]] · [[Non-Stationarity]] · [[Universal Model]] · [[DeepLOB]] · [[LOBCAST]] · [[TickSSM]] · [[LOBRE]]
