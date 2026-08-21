# Methodology

## 1. Origin

This project began as a replication of a sell-side equity-research approach to
bank stress testing: regressing bank asset-quality metrics against macro
variables (oil price, FX, GDP growth), forecasting them forward under scenario
assumptions, and translating the result into credit-cost and valuation impact.

The original approach used **three separate sub-models**, not one unified model:

1. **Consumer/retail NPL** — direct OLS of aggregate consumer NPL YoY growth
   against YoY % change in oil price, YoY % change in FX, and GDP growth, with a
   **4-quarter lead** structure (today's macro shock predicts NPL growth four
   quarters out).
2. **Micro / small-business NPL** — the same direct-regression approach, but
   against inflation, domestic fuel price, FX, and GDP growth.
3. **Corporate NPL — an indirect "bridge"** — direct regression fit poorly (weak
   R², insignificant t-stats), so instead: regress ~800 listed companies' EBITDA
   against oil/FX/GDP → project EBITDA interest coverage per company per
   scenario → flag companies below 1.0× coverage as at-risk → cross-reference a
   bank-to-borrower exposure database to get each bank's % of book newly at risk.

Forecast NPL growth was converted to credit-cost bps (assuming ~50% coverage),
fed through each bank's income statement, then into a Gordon Growth Model for
price targets.

### Limitations of that original methodology

Identified during this project, not disclosed in the source:

- No out-of-sample validation shown anywhere.
- No VIF or multicollinearity diagnostics, despite oil / FX / inflation being
  plausibly correlated.
- Small sample for the EBITDA panel regression (~18 annual observations).
- The 4-quarter lag and the 1.0× coverage threshold are asserted, not
  empirically justified.

Every one of those is something this repo's notebook explicitly instruments.

## 2. What this repo actually models

**Not NPL growth.** NPL data at this aggregate level wasn't available, so the
targets here are three Bank Indonesia banking-system aggregates — **Kredit**
(total loans), **DPK** (third-party deposits), and **LDR** (their ratio). The
methodological machinery is the point; the specific target is a substitute.

## 3. Pipeline

**Frequency matching.** Predictors arrive at mixed frequencies — daily (oil, FX,
yields, DXY, coal, CPO), quarterly (GDP growth, inflation), and event-based (BI
Rate, which only has a value on days the rate moved). All are put on one footing
by reindexing to a daily calendar, forward-filling, then sampling quarter-end.
This treats dense and sparse series identically and correctly.

Targets are monthly and are resampled with `.resample("QE").last()` — matching
Bloomberg's `per=CQ` quarter-end snapshot convention. **Averaging across the
quarter instead was an early bug**, and it materially changes results.

**Feature engineering.** YoY transform (per-variable, config-gated), log
transform, z-score standardization, and arbitrary per-variable lag structures —
all toggled from the single config cell.

**Validation.** Chronological train/test split by default. Random splitting on
autocorrelated macro series lets the model peek at quarters adjacent to its test
points, which inflates apparent skill; the notebook warns about this explicitly
and keeps `random_split` available only for comparison.

**Sweep.** Every feature combination up to `MAX_FEATURES_PER_MODEL` is fit and
scored, each on its own maximal available sample (since coverage differs per
variable), with in-sample metrics (R², Adj R², AIC, BIC) *and* out-of-sample
metrics (RMSE, MAE, MAPE, R²).

**Diagnostics on the winner.** VIF, correlation heatmap, Breusch–Pagan
(heteroskedasticity), Durbin–Watson and Ljung–Box (autocorrelation),
Jarque–Bera plus Q–Q plot (normality), and HC3 robust standard errors.

## 4. Findings

### 4.1 Levels vs. YoY — the central result

Regressing raw price and balance **levels** produces R² of 0.87–0.90 with VIF
around 19–20. That looks excellent and is mostly artifact: trending variables
share a common upward drift that has nothing to do with genuine macro
sensitivity.

Converting to YoY % change drops VIF below 5 — and drops R² hard:

| Target | R² (levels) | R² (YoY) |
|---|---|---|
| DPK | 0.865 | 0.155 |
| LDR | 0.342 | 0.475 |

The DPK collapse is the honest reading: most of the level model's explanatory
power was trend, not relationship. **LDR moves the opposite way** — being a
ratio, it has no mechanical trend to inflate the level regression, so the YoY
specification actually fits better.

### 4.2 In-sample R² conceals failure

A train/test split on the LDR-**level** model:

| Metric | Value |
|---|---|
| Out-of-sample RMSE | 0.0323 |
| Naive "no change from last quarter" RMSE | 0.0139 |
| Out-of-sample R² | **−3.39** |

The model is more than twice as bad as assuming nothing changes. An
in-sample-only R² of 0.342 would have hidden this completely. This is why
out-of-sample scoring is not optional in the sweep.

### 4.3 GDP growth is the one robust predictor

Across every specification tested — LDR level, LDR YoY, various feature subsets
— `gdp_growth` stays significant when almost nothing else does.

### 4.4 The small-sample overfitting trap

An early version of the sweep let a `dxy + cpo` model win with R² = 0.889 — on
**7 observations**, because CPO's history in the source file starts in Nov 2023.
Statistically meaningless. Fixed with `MIN_ABSOLUTE_OBS = 20`, an absolute floor
that runs alongside the relative `n_features + MIN_OBS_MULTIPLIER` rule, so a
short-history variable can't win by shrinking the sample it's judged on.

### 4.5 Two definition/implementation bugs, and what they cost

Both were found after the first full run, and both changed the answer.

**`yield_diff` was defined wrongly.** It had been computed as
`sbn_10y − us_10y`, a sovereign bond spread. The intended variable is
`bi_rate − fed_rate` — the **policy-rate differential** between Bank Indonesia
and the Federal Reserve. Different economic object entirely: one is a market
risk premium on government debt, the other is a central-bank stance gap.

**VIF was computed without the intercept.** `variance_inflation_factor` from
statsmodels requires the design matrix to include the constant column. Without
it, the auxiliary regressions run through the origin and the reported VIFs come
out far too low — the diagnostic silently fails at the one job it has. On the
current best model it reported 1.76 / 1.17 / 1.98 where the correct values are
5.19 / 1.07 / 5.18.

**Effect on the result.** With `yield_diff` corrected, the top-ranked LDR model
changes completely, and improves on every axis:

| | before (wrong `yield_diff`) | after (corrected) |
|---|---|---|
| Features | `sbn_1y + us_12m + fed_rate` | `us_10y + coal + yield_diff` |
| R² | 0.655 | **0.723** |
| n | 40 | 36 |
| Max VIF | ~60 (and mis-computed) | **5.19** |
| Durbin–Watson | 0.86 | **1.414** |

The old winner was three near-identical interest-rate series fitting a trend.
The new one mixes a US rate level, a commodity price, and a policy-stance gap —
economically distinct quantities, and the collinearity drops accordingly.

### 4.6 The winner still isn't clean

`us_10y + coal + yield_diff`, R² = 0.723, n = 36, but:

- **Max VIF 5.19**, right at the conventional threshold. `us_10y` and
  `yield_diff` correlate at **−0.90** — unsurprising, since `yield_diff`
  contains `fed_rate` and US policy and 10Y yields move together.
- **Breusch–Pagan p = 0.0079** — heteroskedasticity present, so the HC3 robust
  standard errors matter here rather than being decoration.
- **Durbin–Watson 1.414** — still below 2, though Ljung–Box at lag 4
  (p = 0.417) does not flag autocorrelation, so this is milder than the old
  model's 0.86.

n also dropped from 40 to 36, because `yield_diff` now depends on `bi_rate`,
whose coverage is shorter than `sbn_10y`'s.

This is left in deliberately. The sweep ranks models by a metric; it does not
certify them. Section 12 exists precisely so the winner gets interrogated rather
than trusted.

## 5. Extensions not implemented

- **HAC / Newey–West standard errors** — the right correction for the
  autocorrelation in 4.6. Flagged, not built.
- **Structural-break testing** (Chow) — the sample spans COVID; a break is
  plausible and untested.
- **Curated non-collinear subsets** — restricting `MAX_FEATURES_PER_MODEL` or
  hand-picking variables that aren't three flavours of the same rate would
  likely beat the automated #1 pick on any measure that matters.
- **Domestic fuel price** — needed for the micro/small-business sub-model; not
  a Bloomberg series, would require manual compilation from Kementerian ESDM /
  Pertamina announcements.
- **NPL-specific targets** — would make this a true replication rather than a
  methodological one.
