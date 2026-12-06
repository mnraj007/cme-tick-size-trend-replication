# Lane 2 Pre-Registration: Tick Size and Trend Following on Six CME Futures

**v1.0 · drafted 2 Dec 2026 · FROZEN 3 Dec 2026 · Budget: 0 prop trials, $0 capital.** The SHA-256 of this exact file is in `prereg_hash.txt`, kept outside the file because writing it in would change it. No outcome unlocks capital or a Lane 1 trial.

**Approved at freeze.** (1) H1, the lagged monthly τ ranking (top 3 vs bottom 3), is the sole primary test; H2 is secondary. (2) ZN commission is $1.66/side (IBKR $0.85 + CBOT $0.80 + NFA $0.01), so ZN costs $17.285/side with one $15.625 tick. (3) Before any real data were loaded, the three random-walk pass rules were recalibrated (§5) and the operational details in §6 were fixed.

**Claim under test.** Kurth, Eisler, Rej & Bouchaud (arXiv:2607.01550): since ~2009, trend PnL is ≈0 on contracts in the lower half of the tick-to-volatility ratio and Sharpe ≈1.0–1.2 in the upper half (their Fig. 11, equal-risk, gross vs net not stated). Asset class does not reproduce the split.

## 0. Data and roll handling
- Inputs: `{SYM}_1m_all_hours.parquet` (UTC index; instrument_id, open, high, low, close, volume) and `{SYM}_sessions.parquet` (one row per RTH session), ES NQ CL GC ZN 6E, Jun 2010–Nov 2026. Databento v.0 (volume-ranked front month), **unadjusted**. Daily bar = session open/close from the sessions file. RTH windows (ET): ES/NQ 09:30–15:59, CL 09:00–14:29, GC 08:20–13:29, ZN/6E 08:20–14:59.
- **Back-adjustment.** At each `instrument_id` change: G = open of first 1m bar of new id − close of last 1m bar of old id. Add G to every earlier bar (additive, Panama-style), then build daily bars. Indicators and vol use only the adjusted series.
- **PnL.** The gap is excluded: position is treated as closed on the last old bar and reopened on the first new bar, charged 2 sides of cost (§4). Every id change is a roll, including flip-backs (count reported).
- **Limitation vs true Panama.** Proper adjustment measures the old–new spread at *one timestamp* from overlapping v.0/v.1 prices. With no v.1, G spans two bars and contains spread + the price move between them: ~1 minute if the switch is mid-session, the 1-hour break or a weekend if it falls on a reopen. Consequences: (i) adjusted levels carry a small random-walk error, one step per roll (~4/yr ES NQ 6E ZN, ~6 GC, ~12 CL); (ii) the in-gap move is lost from indicators and PnL; (iii) roll cost is two outright sides, not a cheaper calendar-spread order (conservative); (iv) no carry signal is possible. Roll yield between rolls is still captured, since each contract's own path is kept. Rolls with |G| > 5σ are listed, not edited. If v.1 is obtained later, OOS is rerun with true Panama as a robustness check only.

## 1. Hypotheses
- **Tick ratio (paper's Eq. 6):** τ_i,m = mean over month m of Ψ_i,t / σ_i,t. Ψ = full-size tick in force (6E: 0.0001 → 0.00005 on 11 Jan 2016; ZN 1/64 throughout). σ = EWMA (span 35) of |ΔP| in price points.
- **Buckets (paper's rule, lagged):** each month rank the six by τ; top 3 = **L**, bottom 3 = **S** for the *next* month. Bucket return = weighted sum of member PnL, weights renormalised within bucket.
- **H1 (sole primary):** ΔSR = SR_L − SR_S > 0, net of costs, OOS. H0: ΔSR ≤ 0.
- **H2 (secondary):** same statistic for the fixed asset-class split {ZN, CL, GC} vs {ES, NQ, 6E}. Paper predicts H1 ≥ H2.
- **Prior expectation (rough, from approximate price/vol levels; replaced by the computed τ table in the Design run):** ZN top every month (τ ≈ 0.05); 6E stays top-3; GC and NQ stay bottom-3; ES drifts L → S as its price rose, CL the reverse. So the labelled split likely misfiles GC and 6E. Our median is of 6 contracts, not the paper's 101: if most of our six sit below the paper's median, the test is effectively ZN vs the rest.

## 2. Signals (fixed, nothing fitted)
- Carver EWMAC(f, 4f) on adjusted daily closes, raw = (EWMA_f − EWMA_4f) / σ^sd_t, f ∈ {4, 16, 64}: **fast 4/16, medium 16/64, slow 64/256** (brackets the paper's 5/20–50/200).
- Forecast scalars fixed from Carver (2015): 7.5, 3.75, 1.87; each capped ±20. Combined = 1.15 × mean of three (fixed FDM), capped ±20.
- No breakout, carry or per-instrument speed filter. No position before 300 sessions of history (~Aug 2011).

## 3. Volatility targeting and sizing
- σ^sd_t: EWMA span 35 of daily adjusted ΔP in price points (never %, CL traded negative Apr 2020), floored at the 5th percentile of its trailing 500 sessions (min 100). pysystemtrade defaults.
- Target, fractional full-size contracts: **N\*_t = (F_t/10) · (C · 0.20 · w_i · IDM) / (σ^sd_t · M_i · 16)**, C = $1m notional, IDM = 1.6 fixed. With fractional size and linear costs, no Sharpe depends on C, IDM or FDM; realised vol is reported, never rescaled to 20%.
- **Weights (primary): by asset class** — ES 0.10, NQ 0.10, ZN/CL/GC/6E 0.20 each, so ES+NQ count as one equity bet. Secondary: 1/6 each.
- Buffer: no trade while held H is within N\* ± 0.1·|N\* at F = 10|; otherwise trade to the nearer edge.

## 4. Costs and decision rules
- **Timing:** N\*_t uses data to close t; filled at close t+1. PnL_t = H_{t−1}·ΔP_t·M_i − c_i·|H_t − H_{t−1}| − roll cost. Robustness: fill at open of session t+1.
- **Cost per side, per full-size-equivalent contract** = 10 × (1 micro tick + $0.91), from the $1.82 micro round trip. ZN traded full size at 1 tick + $1.66 commission (IBKR $0.85 + CBOT $0.80 + NFA $0.01) = $17.285. Micro costs are applied over the whole sample as a hypothetical (MES/MNQ listed 2019, MCL 2021).

| | ES←MES | NQ←MNQ | CL←MCL | GC←MGC | 6E←M6E | ZN |
|---|---|---|---|---|---|---|
| $ per side | 21.60 | 14.10 | 19.10 | 19.10 | 21.60 | 17.29 (17.285) |
| Full-size ticks | 1.7 | 2.8 | 1.9 | 1.9 | 1.7 → 3.5 (2016) | 1.1 |

- Roll cost: 2·c_i·|H| per id change. Large-tick contracts cost fewer ticks but more risk (ZN ≈ 1.1 ticks against a ~25-tick daily σ): this is where a gross effect can die net.
- **Statistic:** Sharpe of daily returns (PnL/C) × 16. p-value and 90% CI for ΔSR from a paired stationary block bootstrap: mean block 20 sessions, 10,000 draws, seed 20261202.
- **SUPPORTED:** one-sided p ≤ 0.05 **and** SR_L > 0, both net.
- **FALSIFIED (this sample):** 90% CI upper bound < 0.5, i.e. a gap half the paper's size is ruled out.
- **INCONCLUSIVE:** anything else. SE(ΔSR) ≈ 0.42 over ~8.9 OOS years (bucket correlation 0.2), so 80% power needs ΔSR ≈ 1.05. If only ZN is truly large-tick, expect INCONCLUSIVE.
- Robustness rows (equal weights, open fill, gross, each speed, leave-one-out, H2, full sample) are reported but **cannot upgrade the verdict**. If ΔSR changes sign when ZN is dropped, it is reported as a ZN result, not a tick-size result.

## 5. Sample split, leakage traps, tests
- **Design** Aug 2011–Dec 2017: one run, pipeline validation only; afterwards only bug fixes (code ≠ this text), each logged with its diff. **OOS** Jan 2018–Nov 2026: one run.
- **Paper overlap:** our window sits inside the paper's 1995–2025 sample and these contracts are likely in its universe. This is a replication on a subset, not independent evidence. Only Jan–Nov 2026 post-dates the paper (reported, not tested).
- **Lane 1 overlap:** OOS covers Lane 1's locked holdout (Sep 2022–Nov 2026). Only daily, bucket-level output is viewed there; the exposure is logged in the Lane 1 register.
- **Roll look-ahead:** confirm Databento ranks v.0 on volume known before the switch; otherwise the roll date leaks information.
- **Toy unit tests (all pass before Design):** (1) constant price → σ guard trips, zero forecast, trades, cost; (2) noisy linear up/down trend → forecast at ±20, positive gross PnL both ways; (3) append test: randomise all data after t, every σ, τ, F, N\*, H dated ≤ t+1 unchanged; (4) +10σ one-day jump on day d → PnL_d = H_{d−1}·jump·M, position first changes at close d+1; (5) synthetic roll, constant spread, no market move → flat adjusted series, PnL = −2c|H| exactly; (6) 1 tick on 1 contract = tick value, 1 round trip = 2c; (7) `is_roll_day` matches sessions containing an id change exactly, no 1m bar in two sessions; (8) 6E Ψ halves on 11 Jan 2016, and bucket membership in month m uses only τ from month m−1.
- **Random-walk sanity (Design calendar):** 1,000 independent Gaussian walks per instrument at Design-median σ, real roll dates, zero spread. Pass: (a) pooled gross portfolio SR (mean of draw mean returns ÷ mean of draw s.d., × 16) within ±0.05; (b) gross ΔSR > 0 in 44–56% of draws; (c) mean(gross SR − net SR) within 10% of mean(annual cost ÷ annual net PnL vol). *Changed at freeze, all three, after synthetic-data probes:* (a) the draft averaged per-draw Sharpe ratios, which sit ≈0.02 below zero on a random walk because trend PnL's mean and spread rise together (correlation ≈0.9 across draws); 1 of 32 probe seeds broke ±0.05 that way, none with the pooled ratio. (b) The draft band of 45–55% is ±3 Monte Carlo s.e.; 1 of 24 probe runs fell outside it. 44–56% is ≈±4 s.e. A real bucket bias would push the share far beyond either band. The rule now names gross returns, because cost differences between buckets shift net ΔSR even with no trend. (c) The draft compared mean net SR with the cost ratio directly; that gap equals the Sharpe bias in (a) plus noise, about three times the 10% band, so it would fail on almost every run. A date-shuffle null (one permutation for all six: kills serial dependence, keeps fat tails and cross-correlation) gives an empirical p for H1, reported beside the bootstrap p.
- **Freeze:** this file is hashed into `prereg_hash.txt`; the notebook carries the same hash and will not run OOS unless this file matches it. Amendments go in a separate dated file with reasons, never into this one. Every pre-registered number is published whatever the outcome.

## 6. Operational details fixed at freeze
1. Sessions: every sessions-file row with finite open and close is used; the `tradable` flag (a Lane 1 filter) is not applied.
2. A switch belongs to the first session whose RTH window ends at or after its first new-id bar. Roll cost there = 2·c·|H_{s−1}| per switch. Open-fill row: H_{s−1} if the last old-id bar is before that window, else H_s. |G| > 5σ uses σ^sd of the session before the roll session.
3. The back-adjustment reference is the last contract in the run's data. Design results use no session, bar or switch after 31 Dec 2017; the roll-timing table may list later switch timestamps.
4. EWMAs follow pandas `adjust=True`. σ^sd: bias-corrected EW std, span 35, ≥10 obs; values < 1e-10 set to 1e-10; floor = rolling 500-session 5th percentile (linear interpolation, ≥100 obs, 0 before that). σ^abs: EW mean of |ΔP|, span 35, ≥10 obs. Price EWMAs: ≥1 obs. Guard: σ^sd missing or ≤ 1e-10 → forecast 0, no position.
5. Warm-up: N\* = 0 for an instrument's first 300 sessions.
6. Portfolio and bucket returns use the union of session dates; an instrument contributes 0 on dates without its session. Sharpe = mean ÷ s.d. (ddof 1) × 16.
7. Buckets: calendar months; ties broken alphabetically; an instrument with no τ in month m−1 is in neither bucket in month m. Leave-one-out keeps the six-way membership and drops one instrument's PnL (weights renormalised). Single-speed rows use that rule's capped forecast without FDM.
8. Bootstrap: percentile method; p = (1 + #{ΔSR\* ≤ 0}) ÷ 10,001; 90% CI = 5th–95th percentiles; indices drawn from `default_rng(20261202)` in chunks of 1,000. If the SUPPORTED and FALSIFIED conditions both hold, the verdict reads "SUPPORTED (gap < 0.5)".
9. Random walk: `default_rng(20261203)`, instruments drawn in the order ES NQ CL GC ZN 6E, real bucket membership. Date-shuffle: 1,000 draws from `default_rng(20261204)`; it permutes, inside the evaluation window, the dates on which all six have a session; history before the window is kept; real membership is used; draw 0 is the identity and must reproduce the observed ΔSR; p = (1 + #{ΔSR_shuffle ≥ ΔSR_obs}) ÷ 1,001.
10. OOS runs once. It needs RUN_OOS = True, the exact confirmation string, a matching SHA-256 of this file, and a prior Design run that the OOS-mode run reproduces to 1e-8. It writes `OOS_LOCK.json` before showing any OOS number and refuses a second run.
11. Test 7: a session "contains an id change" if its closing contract differs from the previous session's, or two ids trade inside its RTH window; the first session is not compared. An A→B→A flip inside one gap between sessions charges two rolls but is not a roll day.
12. Every check above halts the run. A halted run's folder is kept, with the stage it reached in `status.json`.
