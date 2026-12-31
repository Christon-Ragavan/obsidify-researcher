---
type: concept
aliases: [universal model, pooled model, multi-asset model, cross-asset model]
tags: [concept]
---
# Universal Model

## Definition
One model trained on pooled data from many assets, instead of a separate model for each asset. It is applied unchanged to any asset, including assets that were not in the training set.

## Why it matters for LOB / transfer learning
It is the simplest form of cross-asset transfer, and the baseline any transfer or domain adaptation method should beat. If one pooled model already generalises to unseen stocks, the question becomes where and why it stops working.

## Papers
- [[2026-12-01_sirignano_universal-features-of-price-formation]]: a pooled LSTM trained on ~500 Nasdaq stocks beats stock-specific models and transfers to unseen stocks (25/25, +1.45% accuracy on average).
- [[2026-12-02_zhang_deeplob]]: a much smaller version of the idea. Trained on 5 LSE stocks, DeepLOB loses at most 1.55 accuracy points on 5 unseen stocks; the authors call this "universal features".
- [[2026-12-06_cont_price-impact-of-order-book-events]]: a linear precursor. The same OFI → price relation, with slope ≈ c / depth, holds across 50 US stocks, but it is fitted per stock and ĉ varies. A shared functional form, not a shared parameter.
- [[2026-12-16_zhang_relative-order-book-mid-price-forecasting]]: a pooled model over 10 SSE stocks, tested on 11 non-training stocks (NLL 0.94 vs 0.84 on the training stocks' new dates). Scale-invariant inputs ([[RelaLOB]]) narrow the gap more than z-scores. On Nasdaq, the cross-stock test (CSCO/INTC → PCLN/TSLA) goes the other way.
- [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow]]: pooling across asset classes rather than stocks. One model for crypto futures, Nasdaq equities, FX and gold (63 shards, no symbol identifiers per the v1 card), applied unchanged to an unseen coin and to Polymarket.
- [[2026-12-21_linna_lobre-transferable-lob-representations]]: one encoder pre-trained on 6 Nasdaq assets, shared frozen across 18 assets with a small per-task head; better than from-scratch on every one of the 12 main assets (abstract only).
- [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday]]: one pre-trained model serving ~2,000 US stocks through scale-free inputs and a daily context token (one-minute bars). Tested on later dates, not on unseen tickers or other markets.
- [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision]]: a **single-source** variant. A 16-unit MLP trained on AAPL alone, applied unchanged to 71 other Nasdaq stocks, beats each stock's own model (median queue-position error 3.47% vs 3.64%; 50 of 71 stocks) and a pooled own model (3.91%); its logistic version also ties an ES-trained model on CME E-mini futures (5.2% vs 5.2%). Execution task, not prediction.
- [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob]]: pooled on 3 Binance coins (BTC, ETH, SOL) with scale-free L2 inputs and no symbol identity, tested on 2 unseen coins 2 months out (DOGE, XRP) and 2 more 4–6 months out (SUI, AVAX). Volatility holds; net-of-spread edge mostly disappears by the later period. Seen and unseen coins appear pooled in the headline tables.

## Related concepts
[[Transfer Learning]] · [[Pre-training and Fine-tuning]] · [[Domain Adaptation]] · [[Non-Stationarity]] · [[Price Impact]] · [[RelaLOB]] · [[TickSSM]] · [[LOBRE]] · [[HERMES]] · [[Queue Position]]
