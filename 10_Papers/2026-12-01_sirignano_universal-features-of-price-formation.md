---
type: paper
title: "Universal features of price formation in financial markets: perspectives from Deep Learning"
authors: [Justin Sirignano, Rama Cont]
year: 2019
venue: "Quantitative Finance 19(9), 1449–1459 (arXiv 2018)"
arxiv_id: "1803.06917"
url: "https://arxiv.org/abs/1803.06917"
date_added: 2026-12-01
read_depth: full
relevance: 5
tl_angle: cross-asset
status: to-read
tags: [paper, classic, lstm, universal-model, nasdaq]
---
# Universal features of price formation in financial markets: perspectives from Deep Learning

📚 Classic. Picked from [[reading_queue]] because no new paper from the last 14 days scored ≥ 3 (see [[2026-12-01]]).

## TL;DR
One LSTM trained on pooled order-book data from ~500 Nasdaq stocks predicts the direction of the next mid-price move better than models trained per stock. It also works on stocks it never saw, and stays accurate months after training.
The authors read this as evidence of a **universal and stationary** price formation mechanism.

## Problem
LOB models are usually fitted per asset and re-estimated on short recent windows, because of non-stationarity worries. That leaves each model with little data.
The paper asks: is the mapping from order book / order flow history to the next price move the same across assets (universal) and over time (stationary)? If it is, data can be pooled across assets to train much larger deep models.

## Method
- **Target:** direction of the next mid-price change, in event time. With τ_k the times the mid-price changes, the model estimates P[P(τ_{k+1}) − P(τ_k) > 0 | history]. Labels are ±1. Accuracy is the share of price changes whose direction is predicted correctly (coin flip = 50%).
- **Model:** 3 LSTM layers, then a feed-forward ReLU layer and a softmax output. Inputs are the current order book state plus the LSTM's summary of order flow history. The universal model uses 50 units per layer; a 150-unit variant is also tested ("several hundred thousand parameters").
- **Training:** regularised negative log-likelihood, SGD with truncated backpropagation through time. The universal model is trained with asynchronous SGD across 25 GPU nodes, each node drawing random batches from all stocks. The stock-specific models used ~500 GPU nodes, one stock per node.
- **Comparisons:** (1) stock-specific linear (VAR-type features with a logistic link), (2) stock-specific deep model, (3) universal deep model, plus a feed-forward (Markovian) net vs the LSTM, and short vs long history.

## Data & setup
- **Data:** about 1,000 Nasdaq stocks, 1 Jan 2014 – 31 Mar 2017, reconstructed from Nasdaq Level III data with [[LOBSTER]]. All orders, trades and cancellations.
- **Split:** stocks are split into two groups of roughly 500. Training uses stocks from the first group, Jan 2014 – May 2015.
- **Test periods:** June–August 2015 (just after training) and January–March 2017.
- **Horizon:** the next mid-price change. A step averages 1.7 s in this dataset.
- Input LOB depth is not stated in the text (levels 5–10 appear only in a sensitivity figure).

## Results
All accuracy gains are percentage points of directional accuracy, out of sample.
- **Deep vs linear** (≈500 stocks, Jun–Aug 2015): stock-specific deep models beat stock-specific linear models by "between 5% to 10% for most stocks". The universal deep model beats stock-specific linear models by "around 10%".
- **Universal vs stock-specific deep** (Fig. 6, 489 stocks): the universal model "consistently outperforms" the stock-specific ones. Per-stock numbers are only in the figure.
- **Transfer to unseen stocks** (Table 1, 25 stocks): a universal model trained on stocks 1–464 and tested on stocks 465–489 beats stock-specific models trained *on those 25 stocks* in **25/25** cases, **+1.45%** on average. Against a universal model that did see those stocks, it wins 4/25, −0.15% on average, i.e. roughly the same.
- **Unseen stocks at scale** (Figs. 9–10): ~500 never-seen stocks keep "high accuracy" in Jun–Aug 2015 and in Jan–Mar 2017. No numbers in the text.
- **Training window length** (Table 2, 50 stocks, Aug 2015): the model trained on all 19 months beats models trained on the last 1, 3 or 6 months on 100% of stocks, by 7.2%, 3.7% and 1.6% respectively. Authors: "use all available data, rather than an arbitrarily chosen time window."
- **Long memory:** the LSTM "significantly outperforms" the feed-forward (Markovian) net (Fig. 11). 5,000 lags beat 100 lags across 1,000 stocks (Fig. 12); 5,000 steps ≈ 2 hours. No numbers in the text.
- **What didn't help:** normalising inputs (volume, volatility, spread, price level) and splitting by sector or tick size. A model trained only on small-tick stocks does not beat the universal model on small-tick stocks.
- Authors' framing: pooling 1 year of data is "roughly equivalent to using 500 years (!)" of single-stock data. This is their assertion, with no derivation.

## Transfer-learning relevance
This is the baseline result for cross-asset transfer in LOB prediction, even though the paper never uses the words "transfer learning".
- **Cross-asset, zero-shot:** the held-out-stocks test is zero-shot transfer to new target domains, and it beats in-domain training.
- **Cross-regime / cross-time:** the 2017 test is a temporal transfer test without recalibration.
- **Pre-training logic:** "pool everything, train one big model" is the same bet today's LOB foundation models make (pre-train on many assets, then adapt). This paper shows the bet pays off even without fine-tuning.
- **Domain shift handling:** they found input normalisation and grouping by sector or tick size unnecessary. That is a direct, testable claim for any domain adaptation method you propose: does it beat plain pooling?

## Limitations
- Evaluation is directional accuracy only. No trading, costs or profitability.
- One venue (Nasdaq), one asset class (US equities), 2014–2017. Cross-market and cross-asset-class transfer are untested.
- Many results (Figs. 6, 8–12) are given only as plots, with no numbers in the text. The unseen-stock table covers just 25 stocks.
- The paper calls the 2017 test both "18 months after the training period" and "one year" after; the wording is inconsistent.
- No fine-tuning experiment: we don't know whether a short adaptation step on the target stock would add anything on top of the universal model.
- No dedicated limitations section in the paper; the points above are the agent's reading.

## 💭 Agent take
- The headline "universal beats specific" partly mixes two effects: *more data* and *shared structure*. Table 2 (longer windows win) shows data quantity alone matters a lot. A clean test would be a per-stock model with the same number of samples drawn from one long history vs from many stocks.
- "Stationary" here means "accuracy doesn't decay", not "the data distribution doesn't change". The authors say so themselves (Table 2 caption). For the thesis this matters: you can have stable *conditional* behaviour P(move | book) under a shifting *marginal* P(book). That is the covariate-shift setting in [[Domain Adaptation]].
- The +1.45% gain on unseen stocks is modest in absolute terms but consistent (25/25). The open question is where it fails: illiquid names, other venues, crypto, futures.
- Seven years later, papers on order-flow foundation models (e.g. arXiv:2611.14117, fine-tuned on BTC and tested zero-shot on ETH and SOL) still frame cross-asset transfer the same way. This paper is the reference point they build on.

## Links
Concepts: [[Universal Model]] · [[Transfer Learning]] · [[Domain Adaptation]] · [[Pre-training and Fine-tuning]] · [[Non-Stationarity]] · [[Mid-Price Prediction]] · [[Limit Order Book]] · [[LSTM]] · [[Long Memory]] · [[LOBSTER]]
Related papers: [[2026-12-02_zhang_deeplob]] (cites this paper; 5 → 5 stock transfer on the LSE)
Maps: [[LOB Prediction MOC]] · [[Transfer Learning MOC]] · [[Datasets & Benchmarks MOC]] · [[Research Gaps]]

## ❓ Questions for Christon
1. Does your thesis want to beat the universal model by adapting to the target (fine-tuning / DA), or show where universality breaks (other markets, asset classes, illiquid stocks)? Those are two different chapter shapes.
2. Should the "universal pooled LSTM" be a standard baseline in all your experiments?
3. Is next-price-change direction in event time the label you want, or fixed-horizon labels like [[FI-2010]]? It changes how comparable your results are with this paper.

## ✍️ Blog angle
"One model to rule 500 stocks": what Sirignano & Cont found in 2018, why it was surprising, and why every LOB foundation model today is a scaled-up version of their bet.

## My notes
<!-- Christon writes here. Agent never edits this section. -->
