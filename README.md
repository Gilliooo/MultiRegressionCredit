# MultiRegressionCredit

Regression-based analysis of Indonesian banking-system aggregates (**Kredit**,
**DPK**, **LDR**) against 14 macro-financial predictors (13 sourced, 1 computed),
built as a methodological replication and extension of a bank stress-testing
approach used in sell-side equity research.

The centre of the project is a single, fully config-driven Jupyter notebook that
runs an automated feature-combination sweep with time-series-safe validation and
a full battery of regression diagnostics.

> **Research notebook, not a production pipeline.** Results are *associations*,
> not causal effects. The usable sample is roughly 40 quarterly observations —
> treat every coefficient as directional evidence, not proof.

---

## What's in here

```
.
├── dataset/
│   ├── dataframe.xlsx        # 13 macro series, ~10 years (see dataset/README.md)
│   ├── Test.xlsx             # Kredit / DPK / LDR, monthly 2005–2026
│   └── README.md             # provenance, tickers, and how to rebuild the pulls
├── docs/
│   └── METHODOLOGY.md        # source methodology, findings, known limitations
├── notebooks/
│   └── experimental_regression.ipynb
├── outputs/                  # experiment exports (gitignored)
├── requirements.txt
└── LICENSE
```

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/experimental_regression.ipynb
```

Then **Kernel → Restart & Run All**. The notebook resolves its data paths
relative to the repo layout, so it works as-is from `notebooks/`.

## How to run an experiment

Everything is driven by **Section 1 — User Configuration**, the only cell you
should need to edit:

| Setting | What it controls |
|---|---|
| `TARGET` | `"kredit"`, `"dpk"`, or `"ldr"` |
| `CANDIDATE_FEATURES` | Which of the 14 predictors are eligible |
| `USE_YOY_FOR_PRICES` | YoY %-change transform on trending price/level variables |
| `LOG_TARGET` / `LOG_FEATURES` / `STANDARDIZE_FEATURES` | Additional transforms |
| `USE_LAGS`, `LAG_FEATURES` | Per-variable lag structure (e.g. a 4-quarter lead) |
| `MODEL_TYPE` | `OLS` (full inference) or `LinearRegression` / `Ridge` / `Lasso` / `ElasticNet` |
| `VALIDATION_METHOD`, `TEST_SIZE` | Chronological split (default) vs. random split |
| `MAX_FEATURES_PER_MODEL` | Sweep depth — runtime grows combinatorially |
| `MODEL_SELECTION_METRIC` | How the results dashboard is ranked |
| `MIN_OBS_MULTIPLIER`, `MIN_ABSOLUTE_OBS` | Small-sample guardrails |

Change a value, re-run all, and Sections 11–16 give you a ranked dashboard,
diagnostics on the winning model, plots, a plain-English interpretation, and an
automated safeguards summary.

## Notebook structure

1. Configuration
2. Imports
3. Data loading — both workbooks inspected before any structural assumptions
4. Cleaning — per-block parsing with explicit parse-failure reporting
5. Frequency matching — everything standardized to quarter-end via
   reindex-to-daily → forward-fill → `resample("QE").last()`, which handles dense
   daily series and sparse event-based series (BI Rate) identically
6. Feature engineering — YoY / log / standardize / lags, all config-toggled
7. Regression dataset construction
8. Train/test split — chronological by default, with an explicit warning about
   look-ahead bias from random splitting on autocorrelated data
9. Model fitting
10. Automated feature-combination sweep — each combination evaluated on its own
    maximal available sample, scored in-sample (R², Adj R², AIC, BIC) *and*
    out-of-sample (RMSE, MAE, MAPE, R²)
11. Results dashboard
12. Best-model diagnostics — VIF, correlation heatmap, Breusch–Pagan,
    Durbin–Watson, Ljung–Box, Jarque–Bera, Q–Q plot, HC3 robust SEs
13. Visualization — actual vs. fitted, coefficient plot
14. Interpretation
15. Export to `outputs/`
16. Safeguards summary

## Notes on the results

Three findings shaped how the notebook is built, and they're worth knowing
before you read any output — the long version is in
[`docs/METHODOLOGY.md`](docs/METHODOLOGY.md):

- **Levels vs. YoY.** Regressing raw trending levels yields deceptively high R²
  (0.87–0.90) with VIF near 20, because the variables share a common upward
  drift. Converting to YoY drops VIF below 5 and drops R² hard (DPK: 0.865 →
  0.155), which is the honest number. LDR, being a ratio with no mechanical
  trend, behaves the other way round.
- **In-sample R² hides everything.** A train/test split on the LDR-level model
  produced out-of-sample R² = −3.39, worse than a naive no-change baseline.
- **"Best by one metric" ≠ trustworthy.** The current top-ranked LDR model
  (`us_10y + coal + yield_diff`, R² = 0.723, n = 36) still carries max VIF 5.19
  and a Breusch–Pagan p of 0.008. The sweep ranks models; it does not vet them.
  Section 12 exists for that.

`gdp_growth` is the one predictor that holds up as significant across nearly
every specification tested.

## Data

The workbooks are committed so the notebook runs out of the box. They are
derived from **Bloomberg Terminal** pulls (macro predictors) and **Bank
Indonesia** published statistics (banking aggregates). See
[`dataset/README.md`](dataset/README.md) for tickers, pull mechanics, and licensing
caveats — Bloomberg-derived data carries redistribution restrictions, so review
that file before relying on this repo as a data source.

## Known gaps

- Domestic administered fuel price was never sourced (not a Bloomberg series);
  it would be needed to extend toward the micro/small-business sub-model.
- HAC / Newey–West standard errors and formal structural-break testing (Chow)
  are noted as extensions, not implemented.
- The target here is Kredit/DPK/LDR, not NPL growth — NPL-specific data was not
  available at this aggregate level.

## License

Code is MIT-licensed (see [`LICENSE`](LICENSE)). The license covers the code and
documentation only, **not** the third-party data in `dataset/`.
