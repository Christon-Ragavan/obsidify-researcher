---
type: queue
tags: [inbox]
---
# 📚 Reading queue (classics & backlog)

The agent takes the top unchecked item when no new paper scores ≥ 3. Christon can add, remove or reorder items.
Before writing a note, the agent checks each item's details (authors, year, link) against the source.

- [x] Sirignano & Cont (2019), *Universal features of price formation in financial markets: perspectives from deep learning*. A universal model across stocks, so the closest classic to transfer learning.
- [x] Zhang, Zohren & Roberts (2019), *DeepLOB: Deep convolutional neural networks for limit order books*
- [x] Ntakaris et al. (2018), *Benchmark dataset for mid-price forecasting of limit order book data with machine learning methods* (FI-2010)
- [x] Prata et al. (2024), *LOB-based deep learning models for stock price trend prediction: a benchmark study* (LOBCAST)
- [x] Wallbridge (2020), *Transformers for limit order books* (TransLOB)
- [x] Cont, Kukanov & Stoikov (2014), *The price impact of order book events* (order flow imbalance)

## Agent suggestions (not in the queue until Christon moves them up)
The queue above is now empty. These come up again and again in the daily searches. Turn one into a `- [ ]` item above to approve it.
- Shabashev (2026), *Fine-Tuning an Order-Flow Foundation Model for Sub-Second Forecasting*, arXiv 2611.14117. Pre-train → fine-tune on order flow, with a cross-asset section (listed in the 5 Dec log and returned again by the 6 Dec searches; not yet read).
- *Understanding the Inner Workings of a State-Space Foundation Model for Limit Order Books*, arXiv 2610.28753 (title seen in search results only; authors not checked).
- *What Do Foundation Models for Market Microstructure Learn? A Controlled Study with Synthetic Limit Order Books*, arXiv 2610.20104 (title seen in search results only; authors not checked).
- Tran & Yu (2026), *Does a Trading Policy Need to Know What It Trades? Microstructure Invariance and Zero-Shot Transfer of Execution Policies*, arXiv 2611.08701. One RL policy trained on 954 Nasdaq stocks (2019), tested unchanged on unseen stocks, later years, Coinbase crypto pairs and IEX. Execution, not prediction, but a clean zero-shot cross-asset test (PDF skimmed on 9 Dec, not read in full).
- Bismuth et al. (2026), *Adversarial Post-Training of Foundation Models for High-Frequency Trading*, arXiv 2610.25604 (ICAIF '26). A pre-trained Mamba LOB-message generator (LOBSTER GOOG) gets a GAN + evolution-strategies post-training stage on LoRA weights; single asset, so no cross-asset test (PDF summary read on 11 Dec, not read in full).
- Mejia Becerra, Peters & Hu (2026), *Two-Time-Scale Transfer Learning for Market-by-Order Micro-Return Forecasting*, SSRN 6424798 (submitted; no arXiv version found). A CNN-LSTM backbone learns features from event-driven order book data and a light ARMAX-GARCH-DeepLOB "adapter" does the forecasting; synthetic LOB data plus Intel (INTC) market-by-order data. Explicitly a transfer-learning paper on LOB forecasting (details from the code repo's README on 13 Dec). **SSRN page checked on 18 Dec:** written 6 Mar 2026, posted 17 Mar 2026, 82 pages; keywords include Transfer Learning, Limit Order Book and High-Frequency Data. The abstract frames it as closing a "simulation-to-reality" gap (hybrid "TTSTL" framework, tested on synthetic and INTC market-by-order data, better RelMAE than standalone deep-learning baselines).
- Linna, Baltakys, Iosifidis & Kanniainen (2025), *LOBERT: Generative AI Foundation Model for Limit Order Book Messages*, arXiv 2511.12563 (v2 Sep 2026). An encoder-only BERT-style model, one token per LOB message, fine-tuned for mid-price movement and next-message prediction. The predecessor of [[LOBRE]] (added 21 Dec from the arXiv abstract page; not read).
