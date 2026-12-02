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

## Related concepts
[[Domain Adaptation]] · [[Pre-training and Fine-tuning]] · [[Non-Stationarity]] · [[Universal Model]] · [[DeepLOB]]
