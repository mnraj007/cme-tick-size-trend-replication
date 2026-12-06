# CME tick size and trend following: a pre-registered replication, falsified on this sample

This repo tests one claim from Kurth, Eisler, Rej & Bouchaud ([arXiv:2607.01550](https://arxiv.org/abs/2607.01550)). The paper finds that since about 2009, trend following has earned roughly nothing on futures whose tick is small relative to their daily volatility, while large-tick futures kept a Sharpe ratio of about 1.0–1.2. The test here uses six CME futures (ES, NQ, CL, GC, ZN, 6E) from June 2010 to November 2026. Every rule was written into a specification that was frozen and hashed before any real data were loaded.

**Pre-registered verdict (H1, out of sample): FALSIFIED (this sample).** Out of sample, the large-tick bucket had a lower net Sharpe than the small-tick bucket: +0.266 against +0.469, a gap (ΔSR) of -0.203. The upper bound of the 90% bootstrap confidence interval is +0.454. That is below the pre-registered threshold of 0.50, which is half the gap the paper reports.

Companion project: [cme-preregistered-backtests](https://github.com/mnraj007/cme-preregistered-backtests), pre-registered intraday backtests on the same CME 1-minute data. Both repos are research records, not investment advice. This project used no capital and no prop-firm evaluations.

## Results

SR_L and SR_S are the annualised Sharpe ratios of the large-tick (L) and small-tick (S) buckets; ΔSR = SR_L − SR_S. "Union sessions" are dates on which at least one of the six contracts had a session.

### Out of sample: Jan 2018–Nov 2026 (2,302 union sessions, run once)

Run `run_OOS_20261205T082335Z`. The run wrote `OOS_LOCK.json` before showing any out-of-sample number, and the notebook refuses a second OOS run.

| Test | SR_L | SR_S | ΔSR | One-sided p (bootstrap) | p (date shuffle) | 90% CI for ΔSR |
|---|---|---|---|---|---|---|
| **H1 primary** (net, asset-class weights, close fill) | +0.266 | +0.469 | -0.203 | 0.6929 | 0.618 | [-0.876, +0.454] |
| H1, gross of costs | +0.337 | +0.490 | -0.152 | 0.649 | | |
| H2, fixed {ZN, CL, GC} vs {ES, NQ, 6E} | +0.522 | +0.108 | +0.414 | 0.187 | | [-0.337, +1.134] |
| H1, full sample Aug 2011–Nov 2026 (secondary) | +0.194 | +0.400 | -0.206 | 0.754 | | [-0.705, +0.274] |
| H1, Jan–Nov 2026, after the paper (descriptive, not tested) | +1.026 | -0.114 | +1.140 | | | |

- H1 − H2 = -0.617. The paper predicts this is ≥ 0. This comparison is descriptive.
- Portfolio (all six, asset-class weights): net Sharpe +0.459, gross Sharpe +0.521, realised volatility 17.6%.
- Per-instrument OOS statistics are not reported, on purpose. The OOS window overlaps a locked holdout window (Sep 2022–Nov 2026) reserved for the author's intraday work, and the frozen spec allows only bucket-level output there. That exposure was logged on 2026-12-05 UTC.

### Design: Aug 2011–Dec 2017 (1,649 union sessions, pipeline validation only, no verdict)

| Test | SR_L | SR_S | ΔSR | One-sided p (bootstrap) | p (date shuffle) | 90% CI for ΔSR |
|---|---|---|---|---|---|---|
| **H1 primary** (net, asset-class weights, close fill) | +0.077 | +0.282 | -0.205 | 0.684 | 0.702 | [-0.928, +0.489] |
| H2, fixed {ZN, CL, GC} vs {ES, NQ, 6E} | -0.128 | +0.518 | -0.646 | 0.897 | | |

- Portfolio (all six, asset-class weights): net Sharpe +0.219, gross Sharpe +0.304, realised volatility 15.4%.
- Net Sharpe per instrument: ES +0.372, NQ +0.471, CL +0.295, GC -0.232, ZN -0.359, 6E +0.277.

### Data and pipeline checks

- 33.7M 1-minute bars across ES, NQ, CL, GC, ZN and 6E, Jun 2010–Nov 2026.
- Session open, close and bar count match the 1-minute bars inside the regular-hours (RTH) windows at a rate of 1.0000.
- 542 of 542 Databento v.0 contract rolls fall strictly at UTC date boundaries: 0 inside RTH, 0 flip-backs, 0 roll gaps larger than 5σ.
- 9/9 unit tests pass. These are the 8 pre-registered tests, with test 7 run once on a fixture and once on the real files (0 roll-flag mismatches).
- 3/3 random-walk sanity checks pass: pooled gross Sharpe -0.0096, 51.6% of draws with gross ΔSR > 0, 0.00% cost-ratio gap.
- No code was edited between the Design run and the OOS run, and no run failed.

## Key findings

- **Both windows point the same way.** ΔSR was -0.205 in Design and -0.203 out of sample. Both are the opposite sign to the paper's prediction.
- **Costs do not explain the result.** Gross of costs, the OOS gap is still negative (-0.152).
- **"Falsified" here is narrow.** It means a gap of +0.50 or more is ruled out, at the 90% interval's upper bound, on these six contracts. It does not refute the paper's 101-contract result:
  - Our buckets are a median split of six contracts. The paper places bonds almost entirely in its large-tick half, and only one of our six (ZN) is a bond. The spec flagged in advance that the test may then be close to "ZN against the rest".
  - The window sits inside the paper's own 1995–2025 sample. This is a replication on a subset, not independent evidence.
- **The asset-class split is inconsistent across windows.** It went the other way out of sample (H2 ΔSR +0.414) but was not significant (p 0.187), and it was -0.646 in Design.
- **The 2026 gap is not evidence.** Jan–Nov 2026 is the only data after the paper. Its +1.140 gap covers about 11 months and was not tested.
- **Trend following itself was positive net of costs** in both windows: portfolio net Sharpe +0.219 in Design and +0.459 OOS.

## Protocol

- **Frozen spec:** [`prereg/lane2_preregistration_v1_frozen.md`](prereg/lane2_preregistration_v1_frozen.md), SHA-256 `04a2418f49099369661864f614455f17f6f0dec0460159bb61cfd1f5be1493df`, recorded in [`prereg/prereg_hash.txt`](prereg/prereg_hash.txt). The notebook carries the same hash and refuses to run OOS if the file does not match. To check it: `cd prereg && sha256sum -c prereg_hash.txt` (on macOS: `shasum -a 256 -c prereg_hash.txt`).
- **One primary test (H1).** Robustness rows are reported but cannot change the verdict. They are: equal weights, fill at the next session's open, gross of costs, each signal speed alone, leaving out each instrument, H2, and the full sample.
- **Decision rules, fixed in advance:**
  - SUPPORTED: one-sided p ≤ 0.05 and SR_L > 0, both net of costs.
  - FALSIFIED (this sample): upper bound of the 90% CI below 0.5.
  - INCONCLUSIVE: anything else.
  
  Before the run, the spec estimated that with about 8.9 OOS years, 80% power would need a ΔSR of about 1.05. It expected INCONCLUSIVE if only ZN turned out to be truly large-tick.
- **Design then OOS.** The Design run (Aug 2011–Dec 2017) only validates the pipeline; after it, only bug fixes were allowed and none were needed. The OOS run (Jan 2018–Nov 2026) needs four things before it starts:
  - a `RUN_OOS` flag and an exact confirmation string;
  - a matching spec hash;
  - a prior Design run whose numbers it reproduces to within 1e-8;
  - no existing OOS lock file.
- **Leakage controls.**
  - Trades fill at the next session's close (T+1).
  - All moving averages and volatility estimates are causal. An "append test" randomises everything after day t and checks that nothing dated up to t changes.
  - Bucket membership for each month uses only the previous month's tick ratio.
  - The Design run reads no session, bar or roll after 31 Dec 2017.
- **Changed at freeze, before any real data were loaded:** the three random-walk pass rules were recalibrated after probes on synthetic data showed the draft versions would fail by chance. The reasons are in spec §5.

## Method

- **Data:** Databento CME 1-minute bars, continuous front month ranked by volume (`v.0`), unadjusted. Daily bars are regular-hours sessions, using these windows (ET): ES/NQ 09:30–15:59, CL 09:00–14:29, GC 08:20–13:29, ZN/6E 08:20–14:59.
- **Rolls:** at each `instrument_id` change, G = open of the first new-contract bar − close of the last old-contract bar. G is added to all earlier bars (additive back-adjustment), so the gap never counts as profit or loss. Each roll is charged as two sides of trading cost.
- **Tick ratio and buckets:** τ is the monthly mean of tick size ÷ exponentially weighted mean of |daily price change| (span 35). This is the paper's definition. 6E's tick halves from 0.0001 to 0.00005 on 11 Jan 2016. Each month the three highest-τ contracts form L and the other three form S, ranked on the previous month's τ.
- **Signals:** Carver EWMAC 4/16, 16/64 and 64/256 on adjusted daily closes, normalised by daily price volatility. Fixed forecast scalars 7.5, 3.75 and 1.87, each capped at ±20. Combined forecast = 1.15 × the mean of the three, capped at ±20. Nothing was fitted.
- **Sizing:**
  - Volatility: EWMA (span 35) standard deviation of daily price changes, in price points, floored at the 5th percentile of its trailing 500 sessions.
  - Target position: N\* = (F/10) · (C · 0.20 · w · IDM) / (σ · M · 16), with C = $1m notional and IDM = 1.6. Positions are fractional.
  - Weights by asset class: ES 0.10, NQ 0.10, and 0.20 each for ZN, CL, GC and 6E.
  - A 10% no-trade buffer, and no position during the first 300 sessions.
- **Costs per side, per full-size contract equivalent:** micro contracts at 1 tick slippage plus $0.91 commission, scaled ×10. ZN trades full size at 1 tick + $1.66.

  | ES via MES | NQ via MNQ | CL via MCL | GC via MGC | 6E via M6E | ZN |
  |---|---|---|---|---|---|
  | $21.60 | $14.10 | $19.10 | $19.10 | $21.60 | $17.285 |

- **Statistics:** Sharpe of daily returns × 16. p-values and 90% CIs come from a paired stationary block bootstrap (mean block 20 sessions, 10,000 draws, seed 20261202). A date-shuffle null uses 1,000 draws, with one permutation applied to all six contracts.

## Limitations

- **v.0 back-adjustment vs true Panama adjustment.** True Panama adjustment measures the old-to-new contract spread at a single timestamp, which needs overlapping front and second-month (v.0 and v.1) prices. This repo has only v.0, so the gap G spans two bars and includes any price move between them. Here every roll fell at a UTC date boundary, so the gap spans about a minute when trading is continuous, or the break or weekend if the roll lands on a reopen. Consequences:
  - The adjusted levels carry a small error at each roll.
  - The move inside the gap is lost.
  - Roll cost is charged as two outright trades rather than a cheaper calendar-spread order.
  - A carry signal cannot be built.
- **Six contracts, not 101.** The buckets are a median split within six contracts, so the result says little about the paper's universe.
- **Micro-contract costs are hypothetical for most of the sample.** They are applied throughout, although MES and MNQ listed in 2019 and MCL in 2021.
- **Unverifiable roll ranking.** Whether Databento ranks v.0 on volume known before each roll cannot be checked from v.0 bars alone.

## Reproduce in Google Colab

Everything runs in one notebook; there are no command-line scripts.

1. **Data (licensed, not included).** Under `MyDrive/Trading_2026/data/`, create two files per instrument:
   - `{SYM}_1m_all_hours.parquet`: UTC tz-aware `DatetimeIndex`; columns `instrument_id, open, high, low, close, volume`.
   - `{SYM}_sessions.parquet`: one row per RTH session, built from the 1m file with the windows above; tz-naive `DatetimeIndex` named `session`; columns `open, high, low, close, volume, n_bars, first_min, last_min, n_ids, instrument_id, is_half_day, two_ids, is_roll_day, tradable`.
   
   The notebook `01_databento_6_instruments_pull_and_clean.ipynb` in the companion repo pulls and cleans these data. The Lane 2 notebook checks every session's open and close against the 1m bars and stops if they disagree.
2. **Spec.** Upload `prereg/lane2_preregistration_v1_frozen.md` unedited to `MyDrive/Trading_2026/prereg/`. Any change to the file, including line endings, breaks the hash.
3. **Open** `notebooks/04_lane2_tick_size_trend.ipynb` in Colab (File → Open notebook → GitHub, or upload it).
4. **Design run.** In §0 set `RUN_OOS = False` and `OOS_CONFIRM = ""`, then Runtime → Run all and allow Drive access. The notebook runs in this order:
   1. Loads the data and prints the v.0 roll diagnostic.
   2. Runs the unit tests.
   3. Prints the τ table.
   4. Runs the random-walk checks.
   5. Prints the Design results.
   
   Any failed check stops the run. Outputs go to `MyDrive/Trading_2026/results/lane2/run_DESIGN_<UTC time>/`.
5. **OOS run (once).** Set `RUN_OOS = True` and paste `OOS_CONFIRM_REQUIRED` into `OOS_CONFIRM`, then Run all. The run reproduces the latest Design run first, writes `OOS_LOCK.json`, and prints the pre-registered verdict. A second OOS run in the same Drive is refused.

The committed notebook is the copy that ran OOS, so §0 shows `RUN_OOS = True`. Results depend on the exact data pull. The reproduction check compares runs on the same Drive data, not across separate downloads.

## Repository layout

```
cme-tick-size-trend-replication/
├── README.md
├── LICENSE
├── .gitignore
├── .gitattributes
├── prereg/
│   ├── lane2_preregistration_v1_frozen.md   frozen spec (hashed)
│   └── prereg_hash.txt                      SHA-256, sha256sum -c format
├── notebooks/
│   └── 04_lane2_tick_size_trend.ipynb       the whole pipeline, as run
└── results/
    ├── run_log.csv
    ├── OOS_LOCK.json
    ├── run_DESIGN_<UTC time>/               Design outputs (results, unit tests, random walk, τ, rolls)
    └── run_OOS_20261205T082335Z/            OOS outputs (results, verdict, bucket-level daily returns)
```

## License

MIT for code and text. Market data come from Databento under its own licence and are not included.
