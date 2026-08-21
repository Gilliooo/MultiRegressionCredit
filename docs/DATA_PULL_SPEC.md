# Bloomberg Pull Specification

Target state for a re-pull of `dataframe.xlsx`. Written 2026-08-21.

The single biggest win is **history**: `Test.xlsx` already holds 86 quarters
(2005Q1–2026Q2) while every current predictor starts 2016Q1, so half the target
history is unusable. Extending the macro pull roughly doubles the sample and —
more importantly for a stress-test model — adds the 2008 GFC and the 2013 taper
tantrum. The current sample contains exactly one stress episode (COVID).

**Verified on the terminal, 2026-08-21:**

| Ticker | Series | Currency | Magnitude | Start | Use |
|---|---|---|---|---|---|
| `IDGDP Index` | Indonesia GDP **Current Prices** (NSA, Value) | IDR | Billions | **Q1 1990** | Denominator for `credit_to_gdp` |
| `IDGDPY Index` | Indonesia GDP Constant 2010 Prices YoY | % | — | — | Real growth predictor |
| *(real level)* | Indonesia GDP Constant 2010 Prices (NSA, Value) | IDR | Billions | **Q1 2008** | Not needed |
| `ECOXIDN Index` | Indonesia Nominal GDP **(Billion USD)** NSAAR | **USD** | Billions | ~2000 | **Do not use** — see §4 |

`IDGDP` is a **quarterly flow**, not an annual rate. Confirmed by cross-check:
`IDGDP × 4 = 26,208,272 IDR bn` vs `ECOXIDN × USDIDR = 26,263,015 IDR bn`, a
0.21% difference. So the construction is `.rolling(4).sum()`.

Because `IDGDP` starts 1990 — fifteen years before the target — the rolling
4-quarter window costs **zero** observations. `credit_to_gdp` is usable for the
full **86 quarters**, against ~37 today (2.3×). The target file is now the
binding constraint, not the macro data.

---

## 1. Global settings

| Setting | Value | Why |
|---|---|---|
| Start date | **2005-01-01** | Matches `Test.xlsx`, which starts 2005-01. Pull earlier where free (`IDGDP` goes to 1990) — extra history costs nothing and feeds the rolling window |
| End date | **One common date for every series** | Yields currently stop 2025-12-31 while oil/FX run to 2026-08-21, which silently costs 2026Q1–Q2 for any model containing a rate |
| Frequency | **Daily** where available (`per=D`) | Keeps the quarter-end vs quarterly-average choice open. Do **not** pull `per=CQ` — that bakes in a decision worth ~0.87× a typical quarterly move for oil |
| Fill | No forward-fill in Excel | The notebook handles it, bounded by each series' own last observation |

Quarterly and event-based series stay at their native frequency — the pipeline
aligns them.

---

## 2. Layout — the change that removes a whole class of bug

**Current layout:** thirteen side-by-side blocks, each with its own date column,
blank spacer columns between, labels in row 2, and mixed sort order (daily series
newest-first, quarterly oldest-first).

This forces the loader to hardcode column indices:

```python
("sbn_10y", 17, 18, "rate"),   # breaks silently if a variable is inserted
```

Insert one variable and the parser reads the wrong column while returning
perfectly plausible numbers.

**Target layout — one shared date column, one column per variable:**

```
Date        Brent   USDIDR   GDP_REAL_YOY   GDP_NOM   CPI   BI_POLICY   SBN10Y  ...
2005-01-03  42.12   9165                              ...
2005-01-04  41.87   9170                              ...
```

The loader then collapses to `pd.read_excel(path)` and index drift becomes
impossible. If mixed frequencies make one sheet awkward, use **one sheet per
frequency** (`daily` / `quarterly` / `events`) — still far better than thirteen
blocks.

Sort every sheet **oldest-first**, consistently.

---

## 3. Variables

### Keep (existing 13)

| Column name | Series | Notes |
|---|---|---|
| `oil_price` | **`CO1 Comdty`** — ICE Brent | **Confirmed on terminal:** Generic 1st 'CO' Future, ICE Futures Europe, USD/bbl, exch symbol BRN. Letter O, not zero |
| `usd_idr` | USD/IDR spot | |
| `gdp_growth` | Indonesia real GDP YoY % | **`IDGDPY Index`** — constant 2010 prices. The underlying real level series starts Q1 2008, so this is the shortest of the GDP family |
| `inflation` | Indonesia CPI YoY % | |
| `bi_rate` | BI policy rate | **Splice hazard — see §4** |
| `sbn_10y` | Indonesia govt bond 10Y | |
| `sbn_1y` | Indonesia govt bond 1Y | |
| `us_10y` | US Treasury 10Y | |
| `us_12m` | US Treasury 12M | |
| `fed_rate` | US Fed funds | |
| `dxy` | Dollar index | |
| `coal` | Newcastle coal | |
| `cpo` | **`KO1 Comdty`** — Bursa Malaysia FCPO | **Confirmed on terminal:** Generic 1st 'KO' Future, MYR/MT, 25 metric tons, exch symbol FCPO. Ticker is correct — only the date range was wrong. See §4 |

### Add

| Column name | Series | Why |
|---|---|---|
| `gdp_nominal` | **`IDGDP Index`** — Indonesia GDP Current Prices | **Confirmed:** IDR, Billions, NSA quarterly *Value* (a flow, not annualised), starts Q1 1990. Denominator for `credit_to_gdp` |

### Consider adding — different channels, not more rates

Six of the current thirteen variables are interest rates that move together.
That is why the old "best" model was three flavours of the same thing with
VIF 60. A seventh rate adds nothing; these add dimensions:

| Candidate | Why it is additive |
|---|---|
| **Indonesia export value / trade balance** | Most direct macro link to corporate loan demand and repayment capacity. Indonesia is a commodity exporter — when export revenue collapses, credit quality follows. Probably the highest-value missing variable |
| **Nickel** | Now a major Indonesian export, moves independently of coal and oil |
| **Manufacturing PMI** | Forward-looking activity read, monthly, uncorrelated with the rate complex |
| **Foreign ownership share of SBN** | Capital-flight sensitivity; a genuine leading indicator of stress |

### The target question

The methodology being replicated models **NPL growth and credit cost** — asset
quality. This project models `kredit` / `dpk` / `ldr` — balance-sheet
aggregates. Different phenomena. If Bloomberg carries Indonesian banking-system
NPL, or NPL from Big 4 company financials (Mandiri, BRI, BCA, BNI), that turns a
methodological exercise into a real replication.

---

## 4. Known hazards

### BI policy rate — definition change, August 2016

Bank Indonesia replaced the **BI Rate** with the **BI 7-Day Reverse Repo Rate**
in August 2016. This is very likely why the current series starts in 2016.
Extending to 2005 means splicing two differently-defined series, and the level
shift between them is real, not a data error.

Options, in order of preference:

1. Look for a single Bloomberg "effective policy rate" series that already
   splices them.
2. Pull both, join at the changeover, and **document the join date in the
   workbook**. Add a `policy_rate_regime` flag column so the break is testable
   later rather than invisible.
3. If neither is clean, keep `bi_rate` starting 2016 and accept that models
   using it have a shorter sample than models that don't. The pipeline already
   handles per-variable coverage correctly.

Verify the exact changeover date on the terminal.

### Indonesian GDP rebase

Indonesia's national accounts were rebased from a 2010 base year, and BPS
revised the back series. Bloomberg usually splices this, but a 2005 pull crosses
the boundary. **Plot the full series once** and look for a discontinuity around
the rebase — a visible level shift means two definitions are being joined, same
class of problem as the BI Rate.

### ECOXIDN — a trap, not just the wrong ticker

`ECOXIDN Index` (Indonesia Nominal GDP, Billion USD) is denominated in **USD**.
Dividing IDR credit by USD GDP gives:

```
kredit_IDR / GDP_USD  ==  (kredit_IDR / GDP_IDR) x USDIDR
```

The exchange rate becomes a **multiplicative factor inside the target**, and
`usd_idr` is already a candidate predictor in the same model — a guaranteed
spurious relationship. It is well hidden: the ratio comes out at 34.3%,
entirely plausible for Indonesia, so nothing in the output looks wrong.

It is also `NSAAR` — already at an annual rate, so it would need
`.rolling(4).mean()` rather than `.sum()`. Use `IDGDP Index` instead.

### CPO — a date-range fault, not a ticker fault

`KO1 Comdty` was verified on the terminal and **is** the right ticker: Bursa
Malaysia FCPO, MYR/MT, and its levels match the existing column exactly
(current 4,756; 52-week 3,883–4,786; existing column 3,546–4,959).

The problem is purely that the previous pull started **2023-11-15**. FCPO has
traded since the 1980s. Re-pull from 2005 and the variable becomes usable.

This series has sabotaged the analysis three separate times: a `dxy + cpo` model
"winning" with R² = 0.889 on **7 observations**, and twice more by collapsing
correlation samples through listwise deletion. Fixing the date range removes all
three failure modes at once.

**Note on the earlier `C01` story.** The project record says `C01` (zero)
resolved to Crude Palm Oil. That is not accurate — **`KO1`** is the palm oil
ticker. The ~3,000–7,500 values that appeared match FCPO in MYR/MT. The lesson
(always run `DES`) stands; the specific claim about `C01` does not.

### CPO currency mismatch

`KO1` is denominated in **MYR per metric ton**, while the rest of the price set
is USD or index-based:

```
oil USD/bbl | coal USD/t | cpo MYR/MT | dxy index | usd_idr IDR/USD
```

A ringgit price moves on MYR strength as well as palm oil fundamentals, so part
of what `cpo` measures is Malaysian currency movement. Milder than the `ECOXIDN`
problem — MYR is not itself a predictor, so there is no self-referential loop —
but it blurs the variable's meaning.

Options: Bursa's USD-denominated CPO contract (FUPO), a USD cash CPO quote, or
convert `KO1 × USDMYR`. Lower priority than the date-range fix.

### BDH array spill

Enter the formula **once, in a single cell**, and let it spill down and right.
Pasting it into every row blocks the spill and produces `#N/A` throughout.

---

## 5. Per-series verification, before saving

For every ticker, run `DES` and confirm:

- [ ] **Description matches intent** — this is the check that would have caught
      `CO1` vs `C01` in ten seconds
- [ ] **Units** — %, index points, IDR bn, IDR trn, USD/bbl
- [ ] **Real vs nominal**, where applicable
- [ ] **YoY vs QoQ vs level**, where applicable
- [ ] **History actually starts where expected** — a ticker that only goes back
      to 2016 is worth knowing about before the pull, not after

### Expected values — check the new pull against the old

Every series below should land in roughly the same range as the existing file,
and should hit the anchor value on the anchor date. A new pull that misses these
has the wrong ticker, wrong units, or wrong field — regardless of what `DES`
said.

| Variable | Units | Expected range | Anchor value | Anchor date |
|---|---|---|---|---|
| `oil_price` | USD/bbl | 19.33 – 127.98 | **60.85** | 2025-12-31 |
| `usd_idr` | IDR/USD | 12,948 – 18,178 | **16,690** | 2025-12-31 |
| `gdp_growth` | % YoY | −5.32 – 7.08 | **5.39** | 2025-12-31 |
| `inflation` | % YoY | 1.03 – 5.95 | **2.92** | 2025-12-31 |
| `bi_rate` | % | 3.50 – 6.25 | **4.75** | 2025-12-17 |
| `sbn_10y` | % | 5.886 – 9.036 | **6.086** | 2025-12-30 |
| `sbn_1y` | % | 2.683 – 8.012 | **4.860** | 2025-12-30 |
| `us_10y` | % | 0.507 – 4.990 | **4.167** | 2025-12-31 |
| `us_12m` | % | 0.033 – 5.489 | **3.470** | 2025-12-31 |
| `fed_rate` | % | 0.040 – 5.330 | **3.640** | 2025-12-31 |
| `dxy` | index | 88.593 – 114.106 | **98.322** | 2025-12-31 |
| `coal` | USD/t | 48.50 – 457.80 | **107.50** | 2025-12-31 |
| `cpo` | MYR/MT | 3,546 – 4,959 | **4,014** | 2025-12-31 |

Ranges reflect the 2016–2026 window only. A 2005-start pull will legitimately
exceed them — `usd_idr` below 9,000 in 2005–2011, `bi_rate` above 12% in 2005,
`oil_price` near 145 in mid-2008. **The anchor value is the decisive test**, not
the range.

Two special cases:

- `bi_rate` — check the **mid-2016** value. ≈5.25% means BI7DRR / BI-Rate (what
  you want); ≈6.50–6.75% means the pre-2016 BI Rate, a different instrument.
- `gdp_growth` — the 2020Q2 value must be ≈ **−5.32**. If it is positive or near
  zero, the series is QoQ or nominal, not real YoY.

Then plot each full series once and look for:

- [ ] Level discontinuities (splices, rebases, redenominations)
- [ ] Values outside a plausible range
- [ ] Flat runs that suggest stale forward-filled vendor data

---

## 6. Downstream effects of this pull

- `Test.xlsx` needs **no change** — it already covers 2005–2026.
- New target `credit_to_gdp = kredit / gdp_nominal.rolling(4).sum()` gets built
  in Step 3. The rolling sum matters twice over: credit is a **stock** (a balance
  at quarter-end) while GDP is a **flow** (production during the quarter), so
  dividing by a single quarter gives 2.52 rather than a ratio; and the 4-quarter
  window cancels the seasonality that NSA data carries.
  Rationale: `kredit` and `dpk` are trending nominal levels, so any trending
  predictor correlates with them for reasons unrelated to macro sensitivity —
  that is what produced R² 0.87–0.90 with VIF ~20, collapsing to 0.155 under
  YoY. Dividing by nominal GDP removes the trend **economically** rather than
  mechanically. `ldr` already works this way, which is why it behaved
  differently from `kredit`/`dpk` under YoY.
- Sample for `credit_to_gdp` goes 37 → **86 quarters** (2.3×), since `IDGDP`
  starts 1990 and the rolling window costs nothing. For models using other
  predictors, the sample is whatever those series' history allows — which is
  what this re-pull is for. A 20% test split goes from 7 quarters (close to
  meaningless) to ~17 (a real out-of-sample test).
- Step 4's chronological split is worth building **after** this pull, since a
  split on 82 quarters is a different exercise from one on 37.

---

## 7. Decisions already locked in

| Decision | Value |
|---|---|
| `yield_diff` | `bi_rate − fed_rate` (policy-rate differential) — confirmed |
| `spread_10y` | `sbn_10y − us_10y` |
| `spread_1y` | `sbn_1y − us_12m` |
| Tenor rule | One tenor family per model; never crossed; singles allowed |
| Spread + both legs | Blocked — exactly rank deficient, not merely collinear |
| Aggregation | Configurable `last` / `mean` / `mixed`; coarse series forced to `last` |
| Missing quarters | Kept as NaN, not trimmed |
| Nominal GDP | `IDGDP Index`, level, denominator via `.rolling(4).sum()` |
| Rejected | `ECOXIDN` (USD-denominated — embeds `usd_idr` in the target) |
