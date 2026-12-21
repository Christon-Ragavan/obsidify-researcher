---
type: concept
aliases: [self-supervision, self-supervised pretraining, SSL, unsupervised pre-training]
tags: [concept, method]
---
# Self-Supervised Learning

## Definition
Learning representations from unlabelled data by solving a pretext task built from the data itself. Examples are predicting the next event or a masked part of a sequence (autoregressive or masked modelling), or telling augmented views of the same sample apart (contrastive learning). The learned model is then fine-tuned or probed on the labelled target task.

## Why it matters for LOB / transfer learning
LOB data is plentiful, but labels (and the label choices in [[Mid-Price Labelling]]) are task-specific. Self-supervision lets a model use years of multi-asset message data without committing to one horizon or threshold. It is the usual pre-training step behind LOB foundation models, so for this thesis it is the main route from "train per benchmark" to "pre-train once, transfer to new assets, markets and regimes".

## Papers
- [[2026-12-05_wallbridge_transformers-for-limit-order-books]]: doesn't use it, but argues that the next generation of financial time-series models "should implement self-supervision as pretraining", after its from-scratch Transformer proved sensitive to initialisation and prone to overfitting on [[FI-2010]].
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: pre-trains on raw trade streams with a marked temporal point-process loss, a latent-prediction (JEPA-style) loss, a clock-time summary loss and VICReg against collapse. No labels needed, so it can pool trades from four asset classes.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: pre-trains a transformer on raw Level-3 messages with Aggregate Activity Forecasting (predict future order-flow aggregates from the pooled representation) and BERT-style masked message modelling. Masked modelling alone leaves the pooled vector untrained (a frozen probe does no better than from scratch); adding AAF gives +0.055 Macro-F1. The objective, not just pre-training, is what makes a frozen representation useful (abstract only).

## Related concepts
[[Pre-training and Fine-tuning]] · [[Transfer Learning]] · [[Attention Mechanism]] · [[TransLOB]] · [[Universal Model]] · [[TickSSM]] · [[LOBRE]] · [[Level-3 Order Book Data]]
