---
type: map
tags: [map]
---
# Datasets & Benchmarks MOC

## Datasets
- [[FI-2010]]
- [[LOBSTER]]
- [[Level-3 Order Book Data]] (market-by-order message streams; what LOBSTER reconstructs from)
- LOB-2021 / LOB-2022 (Nasdaq via LOBSTER, defined in [[LOBCAST]], not released)
- [[London Stock Exchange]] (proprietary)
- [[NYSE TAQ]] (US consolidated trades and best quotes, Level I)
- [[ABIDES]] (agent-based market simulator; paired counterfactuals)
- [[Shanghai Stock Exchange]] Level-2 snapshots (3-second cadence, via the Juyuan vendor; proprietary)
- CME E-mini S&P 500 futures, market-by-order via Databento (one day, 3 Mar 2025, used by [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision|Firoozye & Treleaven]]; no note yet)
- [[Binance Futures]] perpetuals: USD-M trade tapes ([[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow|TickSSM 3]]; Binance per its v1 model card) and Tardis top-10-level book snapshots ([[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob|TickSSM 4]])
- LOBench (snapshots used by [[2026-12-15_sun_passive-action-residual-flow-matching|PAR-FM]]; no note yet, details not checked)

## Venues
- [[Nasdaq Nordic]] (source of FI-2010)
- [[London Stock Exchange]]
- US Nasdaq via [[LOBSTER]]
- US consolidated tape (NBBO) via [[NYSE TAQ]]
- [[Shanghai Stock Exchange]] (China A-shares, snapshot data)
- Crypto USD-M perpetual futures on [[Binance Futures]] (BTC, ETH, SOL, SUI and others; trade tapes, and 10-level book snapshots in TickSSM 4), spot FX (EURUSDT), spot gold (PAXGUSDT) and Polymarket CLOBs, all via [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow|TickSSM 3]] (no notes yet except Binance)
- CME Globex (E-mini S&P 500 futures, market-by-order) via [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision|Firoozye & Treleaven]] (no note yet)

## Protocol concepts
- [[Walk-Forward Validation]]
- [[Feature Normalisation]]
- [[Mid-Price Labelling]]
- [[Handcrafted LOB Features]]
- [[Backtesting]]
- [[Probabilistic Forecasting]] (NLL, Brier, calibration)
- [[Realized Volatility]] (RankIC, QLIKE, HAR baseline)

## Benchmarks
<!-- Agent adds benchmark studies here -->
- 📚 [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting]]: Ntakaris et al. (2018). Introduces [[FI-2010]]: 5 Helsinki stocks, 10 days, 144 features, 3-class labels (threshold 0.002, k = 1–10), day-based anchored folds. Baseline F1 ≈ 0.41–0.46 at best. No held-out-stock split.
- 📚 [[2026-12-04_prata_lob-based-deep-learning-benchmark]]: Prata et al. (2024). [[LOBCAST]] framework: 15 deep models re-run on FI-2010 (best F1 82.6) and retrained on LOB-2021/2022 (6 Nasdaq stocks, all models ≈ 48–61 F1). Stocks pooled, no held-out-stock split.
- [[FI-2010]] Setup 1 (9 anchored day-folds) and Setup 2 (train days 1–7, test 8–10): the protocols [[DeepLOB]] reports on. Label definition: see [[Mid-Price Labelling]].

## Papers by dataset
<!-- Agent lists which papers evaluate on which data, which shows where transfer has and hasn't been tested -->
| Paper | Data | Assets | Period | Transfer tested |
|---|---|---|---|---|
| [[2026-12-01_sirignano_universal-features-of-price-formation\|Sirignano & Cont 2019]] | [[LOBSTER]] (Nasdaq L3) | ~1,000 US stocks | 2014–2017 | cross-stock (unseen stocks), cross-time |
| [[2026-12-02_zhang_deeplob\|Zhang et al. 2019 (DeepLOB)]] | [[FI-2010]] · [[London Stock Exchange]] | 5 Nordic stocks · 10 FTSE stocks | 2010 (10 days) · 2017 | cross-stock on LSE (5 → 5 unseen), same period |
| [[2026-12-03_ntakaris_benchmark-dataset-mid-price-forecasting\|Ntakaris et al. 2018 (FI-2010)]] | [[FI-2010]] ([[Nasdaq Nordic]]) | 5 Helsinki stocks | 1–14 June 2010 | next-day only (anchored folds); no cross-stock |
| [[2026-12-04_prata_lob-based-deep-learning-benchmark\|Prata et al. 2024 (LOBCAST)]] | [[FI-2010]] · [[LOBSTER]] (LOB-2021, LOB-2022) | 5 Nordic · 6 Nasdaq stocks (pooled) | 2010 · Jul 2021 · Feb 2022 | cross-dataset by retraining (architecture ranking, not weights); no cross-stock, no 2021 → 2022 test |
| [[2026-12-05_wallbridge_transformers-for-limit-order-books\|Wallbridge 2020 (TransLOB)]] | [[FI-2010]] ([[Nasdaq Nordic]]) | 5 Helsinki stocks (pooled) | June 2010 (train days 1–7, test 8–10) | none (in-domain only; generalisation left to future work) |
| [[2026-12-06_cont_price-impact-of-order-book-events\|Cont, Kukanov & Stoikov 2014 (OFI)]] | [[NYSE TAQ]] (Level I, NBBO) | 50 random S&P 500 stocks | April 2010 (21 days) | none as such: per-stock regressions, same form across stocks; no pooling, no out-of-sample test |
| [[2026-12-15_sun_passive-action-residual-flow-matching\|Sun et al. 2026 (PAR-FM)]] | [[ABIDES]] (simulated) · LOBench-derived snapshots · [[FI-2010]] | not stated in abstract | not stated | new task (4 unseen order sizes) inside the simulator; real data only as diagnostics; no cross-asset |
| [[2026-12-16_zhang_relative-order-book-mid-price-forecasting\|Zhang, Fang & Yang 2026 (RelaLOB)]] | [[Shanghai Stock Exchange]] L2 snapshots · [[LOBSTER]] (Nasdaq) | 10 SSE training stocks + 11 non-training · CSCO, INTC → PCLN, TSLA | SSE 2022–2024 · Nasdaq Jan–Mar 2015 | **cross-stock (held-out stocks) and cross-time (new dates, frozen Q4 2024 test)**, reported separately; no cross-market weight transfer |
| [[2026-12-19_pandey_tickssm-3-nested-multi-horizon-order-flow\|Pandey 2026 (TickSSM 3)]] | trade tapes (L1 executions only): crypto futures, Nasdaq equities, spot FX, spot gold; public [[LOBSTER]] 2012 samples; Polymarket CLOBs | BTC, ETH, SUI + other coins · AAPL, MSFT, SPY · EURUSDT · PAXGUSDT | test: BTC/ETH 16–20 Jan 2025 · SUIUSDT 14 Oct – 12 Dec 2026 · pre-training dates not stated | **cross-asset-class zero-shot** (unseen coin, unseen venue type), frozen-probe and online-adapter variants; per-venue baselines |
| [[2026-12-21_linna_lobre-transferable-lob-representations\|Linna et al. 2026 (LOBRE)]] | Nasdaq [[Level-3 Order Book Data\|Level-3 messages]] (vendor not stated in abstract) | 6 pre-training + 6 held-out assets · 6 additional assets from other sectors | not stated; additional set six months later | **cross-asset (held-out assets) with a frozen encoder, 1 vs 15 days of labels**, plus cross-sector and cross-time (six months later); same venue only |
| [[2026-12-24_iosifidis_hermes-pretrained-foundation-model-intraday\|Iosifidis 2026 (HERMES)]] | FirstRate Data one-minute OHLCV bars (no order book) | monthly top 500 US stocks by dollar volume (1,971 tickers); 200 test stocks per session | Jun 2001 – Nov 2026 (pre-train to Dec 2023, test Jul 2025 – Nov 2026) | **cross-time** (1.5-year gap) and pooled cross-stock within one universe; no unseen-ticker or cross-market test |
| [[2026-12-25_firoozye_queue-position-estimation-l2-l3-supervision\|Firoozye & Treleaven 2026 (queue position)]] | [[LOBSTER]] Nasdaq (10 levels) · full-depth AAPL replays · CME ES market-by-order (Databento) | 71 Nasdaq stocks (27 large-, 16 mid-, 28 small-tick) · AAPL · ES futures | LOBSTER Mar–Jun 2026 (30 days/stock) · AAPL 3–7 Aug 2026 · ES 3 Mar 2025 | **single-source zero-shot cross-stock** (AAPL → 71 stocks) and **cross-asset-class + cross-year** (equities 2026 → futures 2025); cross-feed-granularity (events → 1–100 ms snapshots). Execution target (queue position), not price |
| [[2026-12-30_shadbolt_risto-factored-order-book-tokenization\|Shadbolt et al. 2026 (RISTO)]] | [[LOBSTER]] Nasdaq (event level) | AAPL, TSLA, NVDA | 94 trading days (dates not in abstract) | none reported: within-asset, chronological; test-time training as within-session adaptation |
| [[2026-12-31_pandey_tickssm-4-bounded-drive-oscillatory-ssm-full-lob\|Pandey 2026 (TickSSM 4)]] | [[Binance Futures]] perpetuals: Tardis top-10-level L2 snapshots + trades (first day of each month) | train BTC, ETH, SOL · unseen DOGE, XRP, SUI, AVAX | train 1 Jan – 1 Apr 2025 (4 days) · test 1 Jun, 1 Aug, 1 Oct 2025 · SUIUSDT 14 Oct – 12 Dec 2026 (trades-only variants) | **cross-asset (unseen coins) + cross-time (2 and 4–6 months)**, same venue; seen and unseen coins pooled in headline tables; no pre-training |

Back to [[_Index]]
