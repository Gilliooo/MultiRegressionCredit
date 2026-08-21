# Data

Two workbooks, committed so the notebook runs without a terminal subscription.

---

## ⚠️ Provenance and redistribution

`dataframe.xlsx` is derived from **Bloomberg Terminal** pulls. Bloomberg's terms
restrict redistribution of terminal-sourced data. This repository is public;
if that is a problem for your use case, remove `dataframe.xlsx` from tracking
and rebuild it locally from the ticker list below:

```bash
git rm --cached dataset/dataframe.xlsx
echo "dataset/dataframe.xlsx" >> .gitignore
```

`Test.xlsx` comes from **Bank Indonesia** published banking statistics, which
are public.

Neither file is covered by the repository's MIT license.

---

## `dataframe.xlsx` — macro predictors

Quarterly-quality series, roughly 2015/16 → 2026. The workbook is laid out as
**side-by-side `(date, value)` column pairs**, one pair per variable, with a
text label a couple of rows above each block. The notebook's `BLOCKS` list in
Section 3 maps column indices to standardized names — if you re-pull and the
layout shifts, that list is what needs updating.

| Standardized name | Series | Type |
|---|---|---|
| `oil_price` | Brent crude | level |
| `usd_idr` | USD/IDR spot | level |
| `gdp_growth` | Indonesia GDP growth, YoY % | rate |
| `inflation` | Indonesia CPI, YoY % | rate |
| `bi_rate` | Bank Indonesia policy rate | rate (event-based) |
| `sbn_10y` | Indonesia government bond, 10Y yield | rate |
| `sbn_1y` | Indonesia government bond, 1Y yield | rate |
| `us_10y` | US Treasury, 10Y yield | rate |
| `us_12m` | US Treasury, 12M yield | rate |
| `fed_rate` | US Federal Funds rate | rate |
| `dxy` | Dollar Index | level |
| `coal` | Newcastle coal | level |
| `cpo` | Crude palm oil | level |
| `yield_diff` | `bi_rate − fed_rate` (policy-rate differential) | computed |

### Pull mechanics (Bloomberg Excel Add-in)

Use `BDH` with `per=CQ` for calendar-quarter-end snapshots. Two things that
cost time on the original pull:

1. **Enter the formula once, in a single cell, and let it spill.** Pasting it
   into every row blocks the array spill and yields `#N/A` down the column.
2. **`CO1 Comdty` is Brent — letter O, not zero.** `C01 Comdty` silently
   resolves to Crude Palm Oil futures and returns plausible-looking but wrong
   values (~3,000–7,500 instead of $30–130/bbl).

GDP growth and CPI come off Bloomberg already as YoY rates (distinct tickers
from the price-level series) — no further transformation needed. Price levels
(oil, FX, DXY, coal, CPO) need YoY conversion if trend multicollinearity
matters, which the notebook handles via `USE_YOY_FOR_PRICES`.

### Known data caveats

- **`cpo` has only ~1 year of history** in this file (starts Nov 2023).
  Including it collapses the usable sample. This is exactly what
  `MIN_ABSOLUTE_OBS = 20` in the notebook config guards against — an early run
  let a `dxy + cpo` model "win" with R² = 0.889 on **7 observations**.
- **`bi_rate` is event-based** (~119 points over 10 years — a value only on days
  BI actually moved). The notebook's reindex-to-daily → forward-fill →
  quarter-end pipeline handles this correctly; naive resampling would not.
- A `DIFF YIELD` column header exists in the source workbook but is **empty**.
  `yield_diff` is computed in the notebook (Section 5) as `bi_rate − fed_rate`
  — the **policy-rate differential** between Bank Indonesia and the US Federal
  Reserve, not a sovereign bond spread. Since `bi_rate` is event-based, the
  differential inherits the forward-filled quarter-end value.
- `yield_diff` is strongly negatively correlated with `us_10y` (≈ −0.90 on the
  common sample). They are not interchangeable but they are close to collinear;
  a model containing both sits near the VIF ≈ 5 threshold.
- **Domestic administered fuel price is not available** on Bloomberg — it's a
  government-set retail price (Pertamina / Kementerian ESDM), not market-traded.
  It was never sourced.

---

## `Test.xlsx` — targets

Indonesian banking-system aggregates from Bank Indonesia statistics, **monthly,
2005–2026**:

| Column | Meaning | Unit |
|---|---|---|
| `kredit` | *Kredit / Pembiayaan Yang Diberikan* — total loans extended | Rp bn |
| `dpk` | *Dana Pihak Ketiga — Rupiah* — third-party deposits | Rp bn |
| `ldr` | Loan-to-Deposit Ratio, `kredit / dpk` | ratio |

`ldr` is pre-computed in the file; it was verified to match a fresh
`kredit / dpk` recomputation exactly.

### Alignment

Predictors are quarter-**end** snapshots (`per=CQ`), so targets must be resampled
the same way — `.resample("QE").last()`, **not** averaged across the quarter.
Averaging was an early bug in this project and it does change the results.
