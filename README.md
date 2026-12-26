# Hidden Dividend Errors in Public Stock Data

### When does the data version change the answer?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/asif1424/Hidden-Dividend-Errors-/blob/main/Hidden_Dividend_Errors.ipynb)

Code and results for the paper **"Hidden Dividend Errors in Public Stock Data: When Does the Data Version
Change the Answer?"** by Asifur Rahaman.

Free price files are used in teaching, open-source software and published research, and users usually treat
them as a fixed record of the past. This study compares archived versions of the same US stock histories,
downloaded between January 2016 and December 2026, and asks three questions:

1. If two versions disagree, **which one is wrong**?
2. **Why** is it wrong?
3. **Which empirical results change** as a consequence?

Every number below is printed by [`Hidden_Dividend_Errors.ipynb`](Hidden_Dividend_Errors.ipynb), which is
stored with its outputs. The printed tables are copied verbatim to [`results/`](results/).

---

## Main findings

| | Result |
|---|---|
| Faulty version | The 2018 file disagrees with its reference on **390 of 94,993** daily returns. The 2016 and 2022 files, whose data end seven years apart, disagree on **2 of 123,674** |
| Cause | Dividends were **not adjusted for later stock splits**: 377 errors fall before a stock's last split and 4 after it |
| Test of the cause | An accounting identity predicts the size of the errors; it is the closest of three rules at **9 of 11** splits |
| Long-run returns | Equal-weight return from 1993: **18.9%** a year as recorded, **16.8%** after repair. From 2000 the gap is only 0.27 points |
| Strategies and ML | No full-sample change in the Sharpe ratio of six long–short strategies (including ridge, LightGBM and a neural network) is significant after a Holm correction |
| Still present today | In the December 2026 file, AT&T's 2015–April 2022 return is **3.27%** a year as recorded and **1.28%** after correction |

The data version matters most for **long-run return levels**, much less for portfolio weights, and least for
risk-adjusted comparisons. Comparing two archived files is enough to detect the problem.

---

## Data

All files are public and are read at one fixed Git commit, so the analysis runs on identical bytes. No
commercial database is needed.

| Version | Distributed with | Stocks | From | To | Commit |
|---|---|---|---|---|---|
| V2016-S | [qrmdata](https://github.com/cran/qrmdata), S&P 500 members | 505 | Jan 1990 | Dec 2015 | `fdf2539` |
| V2016-D | [qrmdata](https://github.com/cran/qrmdata), Dow 30 members | 30 | Jan 1990 | Dec 2015 | `fdf2539` |
| V2018 | [PyPortfolioOpt](https://github.com/robertmartin8/PyPortfolioOpt) test data | 20 | Jan 1990 | Apr 2018 | `a6638d2` |
| V2022 | [skfolio](https://github.com/skfolio/skfolio) example data | 20 | Jan 1990 | Dec 2022 | `b61645d` |
| V2026 | [market-data](https://github.com/jiaren19/market-data) archive | 504 | Jan 2015 | Dec 2026 | `e640f32` |

Both V2016 files record their source as Yahoo and their download date as 3 January 2016. The V2026 archive
states that its bars come from the Yahoo Finance chart service. V2018 and V2022 do not name a provider, so the
study makes no claim about their original vendor. Full commit identifiers are in the notebook (Section 2).

---

## Method

**Comparing versions.** A constant difference in scale cancels in returns, so versions are compared on daily
log returns. A stock-day is a *disagreement* when the return gap exceeds 0.1% plus the largest gap that the
rounding of the two files can cause. When two versions agree and both disagree with a third, the third is the
outlier. This is treated as a diagnosis that must be supported by a mechanism.

**The error model.** Let $y$ be the true dividend yield on an ex-date and $k$ the product of all later split
ratios. If the vendor divides old prices by $k$ but leaves the old dividend unchanged, the applied yield is
$ky$ and the return error is

$$g = \log(1-y) - \log(1-ky) \approx (k-1)\,y.$$

This identity makes three testable predictions:

1. **Timing.** Errors occur on ex-dates before a stock's last split, and none after it, where $k = 1$.
2. **Incidence.** Stocks without dividends, or without a later split, have no such errors.
3. **Size.** The error before a split can be predicted from the errors after it. The formula is compared
   with two simpler rules: "no change" and "multiply by the split ratio".

**Repair.** Only the flagged returns of V2018 are replaced by those of a reference version. A copy of V2018
rounded to three decimals serves as a control: it keeps every error and adds only harmless noise.

**Consequences.** Annual returns and maximum-Sharpe weights; six long–short strategies (momentum 12-1,
one-month reversal, low volatility, ridge, LightGBM and a neural network) on five-day returns; paired circular
block-bootstrap tests with three block lengths and a Holm correction; and controlled experiments in a clean
panel of 181 stocks.

---

## Results

### 1. Which version is wrong?

| Pair | Stocks | Stock-days | Disagreements | Largest gap (%) |
|---|---|---|---|---|
| V2016-D and V2018 | 6 | 39,312 | 237 | 26.12 |
| V2016-S and V2018 | 16 | 80,433 | 367 | 26.11 |
| V2018 and V2022 | 10 | 70,484 | 302 | 26.12 |
| V2018 and V2026 | 16 | 13,168 | 18 | 1.37 |
| V2016-D and V2016-S | 30 | 189,494 | 0 | – |
| V2016-D and V2022 | 14 | 91,670 | 2 | 0.25 |
| V2016-D and V2026 | 28 | 7,028 | 0 | – |
| V2016-S and V2022 | 19 | 123,674 | 2 | 1.50 |
| V2016-S and V2026 | 309 | 75,852 | 17 | 13.27 |
| V2022 and V2026 | 20 | 40,220 | 0 | – |

V2018 has hundreds of disagreements with every reference, at every cutoff from 0.05% to 0.5%; the versions
without V2018 differ on at most three stock-days ([`results/02_disagreements.txt`](results/02_disagreements.txt)).
Pairs share stocks and days, so their counts must not be added.

### 2. Why is it wrong?

**Timing.** In the ten stocks with a split in the sample, 377 errors fall before the last split and 4 after it.
For every one of them, the last error before the split comes within three months of it.

| Stock | Last split | Errors before | Last such error | Errors after |
|---|---|---|---|---|
| T | 1998-03-20 | 33 | 1998-01-07 | 3 |
| WMT | 1999-04-20 | 36 | 1999-03-17 | 0 |
| PFE | 1999-07-01 | 38 | 1999-05-05 | 1 |
| GE | 2000-05-08 | 41 | 2000-03-06 | 0 |
| JPM | 2000-06-12 | 42 | 2000-04-04 | 0 |
| XOM | 2001-07-19 | 47 | 2001-05-10 | 0 |
| BAC | 2004-08-30 | 58 | 2004-06-02 | 0 |
| MA | 2014-01-22 | 30 | 2014-01-07 | 0 |
| AAPL | 2014-06-09 | 32 | 2014-05-08 | 0 |
| SBUX | 2015-04-09 | 20 | 2015-02-03 | 0 |

**Incidence.** AMD, Amazon and Facebook (no dividends) and General Motors (dividends, no split) have no errors.
The nine remaining errors (four each in Range Resources and Best Buy, one in Google) are left unassigned.

**Size.**

![Size of the errors](figures/fig1_error_size.png)

Left: errors step down at each split. Right: the error before each of 11 splits against the error predicted
from post-split data by the formula; the line marks equality.

| Rule | Log RMSE | Mean log bias | Closest rule |
|---|---|---|---|
| Formula $g = \log(1-y) - \log(1-ky)$ | **0.287** | 0.180 | **9 of 11** |
| Multiply by the split ratio | 0.531 | 0.477 | 2 of 11 |
| No change | 1.193 | 1.170 | 0 of 11 |

At a 2-for-1 split the error falls on average by a factor of 3.22, while the implied dividend yield changes by
a factor of only 1.19. This is what the formula implies: the error is proportional to $k-1$, not to $k$.

### 3. Is the error still present?

V2026 stores the close before and after dividend adjustment, so the dividend yield it applied is observed
directly and can be compared with V2016 for 309 stocks in 2015 (260 regular dividend payers). For AT&T the
estimated multiplier is $\hat k = 1.326$ on all four ex-dates of 2015, close to the 1,324-for-1,000 adjustment
recorded for the April 2022 WarnerMedia spin-off. V2026 rescales earlier prices for the spin-off but applies the
$0.47 dividend of January 2015 unchanged.

| AT&T, January 2015 to April 2022 | Annual return |
|---|---|
| As recorded in the December 2026 file | 3.27% |
| After dividing earlier yields by 1.324 | 1.28% |

The comparison also shows that the older file is not perfect: for TE Connectivity, V2016 omits the 2015
dividends ([`results/05_current_file_att.txt`](results/05_current_file_att.txt)).

### 4. Long-run returns and portfolio weights

The repair changes 389 of 94,211 stock-days in the 15-stock sample.

| Start | Stocks | V2018 (% a year) | Repaired (% a year) | Overstated by | Largest single-stock error |
|---|---|---|---|---|---|
| 1993 | 12 | 18.90 | 16.80 | **2.10** | AAPL, 6.54 |
| 2000 | 13 | 13.88 | 13.61 | 0.27 | AAPL, 1.89 |
| 2005 | 13 | 12.76 | 12.54 | 0.22 | AAPL, 2.80 |
| 2010 | 14 | 14.99 | 14.55 | 0.44 | AAPL, 4.26 |

Leaving out one stock at a time, the overstatement from 1993 ranges from 1.68 to 2.30 points. A long sample
does not dilute this error; it accumulates it.

![Returns and weights](figures/fig2_returns_and_weights.png)

| Start | Weight moved by dividend errors | Moved by rounding | Moved by sampling noise (median) |
|---|---|---|---|
| 1993 | 17.2% | 0.0% | 34.0% |
| 1996 | 5.3% | 0.0% | 34.9% |
| 2000 | 2.4% | 0.0% | 35.0% |
| 2005 | 4.2% | 0.0% | 32.9% |

The errors shift the maximum-Sharpe portfolio in a systematic direction, but resampling moves it about twice
as much: estimation risk remains the larger problem.

### 5. Trading strategies and machine learning

Annualized Sharpe ratios over 1,121 non-overlapping five-day periods, January 1996 to April 2018, before
trading costs:

| Strategy | V2018 | Repaired | Difference | 95% interval | p (Holm) | Rounding |
|---|---|---|---|---|---|---|
| Equal weight (long only) | 0.968 | 0.939 | 0.028 | [0.017, 0.043] | **0.004** | 0.000 |
| Momentum 12-1 | 0.443 | 0.411 | 0.032 | [0.006, 0.058] | 0.099 | 0.000 |
| Reversal 1m | −0.134 | −0.130 | −0.004 | [−0.028, 0.020] | 1.000 | −0.001 |
| Low volatility | −0.552 | −0.569 | 0.017 | [−0.000, 0.035] | 0.315 | 0.005 |
| Ridge | 0.295 | 0.350 | −0.055 | [−0.179, 0.071] | 1.000 | −0.001 |
| LightGBM | 0.444 | 0.591 | −0.147 | [−0.355, 0.041] | 0.566 | 0.058 |
| Neural net | 0.361 | 0.383 | −0.022 | [−0.130, 0.080] | 1.000 | 0.006 |

Only the long-only portfolio changes significantly, and only by 0.028. The rounding control explains part of
the large LightGBM point estimate: rounding prices to three decimals, which changes nothing of substance, moves
its Sharpe ratio by 0.058, against at most 0.006 for the other strategies.

![Sharpe ratio differences by period](figures/fig3_sharpe_by_period.png)

By period, two intervals of long–short strategies exclude zero (low volatility in 1996–2000, momentum in
2009–2018), out of 18 comparisons and without adjustment for multiple testing
([`results/10_sharpe_by_period.txt`](results/10_sharpe_by_period.txt)).

### 6. Does the download date alone matter?

Each new dividend rescales a stock's whole adjusted history by one constant. For 181 stocks, the adjusted
prices a researcher would have seen in December 2022, 2024 and 2026 were reconstructed for the same 2015–2022
study period (test period 2020–2022):

| Features | Model | Dec 2022 | Dec 2024 | Dec 2026 |
|---|---|---|---|---|
| Scale-free | LightGBM | 0.6658 | 0.6658 | 0.6658 |
| Scale-free | Ridge | 0.6917 | 0.6917 | 0.6917 |
| With price levels | LightGBM | 0.6206 | 0.6771 | 0.6653 |
| With price levels | Ridge | 0.8252 | 0.8098 | 0.7961 |

Features built only from returns and price ratios make a study reproducible across download dates at no cost.

### 7. How large must the errors be?

![Planted dividend errors](figures/fig4_planted_errors.png)

Errors of known size planted in the clean 181-stock panel (2017–2026). The equal-weight return responds roughly
in proportion to $k-1$ and to the share of affected stocks: with $k = 4$ in a quarter of the stocks it is
overstated by 1.56 points a year, and with $k = 8$ in half of them by 7.13. The momentum Sharpe ratio changes by
less than 0.05 for $k \le 4$ but rises by 0.50 at $k = 8$ in half the stocks. The stability of the archived case
is a property of moderate errors, not a guarantee ([`results/12_planted_errors.txt`](results/12_planted_errors.txt)).

### 8. A data-version error bar

![Three sources of uncertainty](figures/fig5_error_bars.png)

For the strategies without training, the version error is below 10% of the sampling error. It is 18.5% for
ridge and 48.3% for LightGBM. For the neural network, the random seed matters far more than the data version.
With two versions, this measure restates the comparison of Section 5 on the scale of a standard error
([`results/13_error_bars.txt`](results/13_error_bars.txt)).

---

## A checklist for adjusted prices

1. **Record the version**: source, download date and a hash or commit, and archive the file used.
2. **Compare with a second version**: compare returns, not prices, and allow for rounding.
3. **Check ex-dates before splits and spin-offs**: an ex-date return well above the price change plus the
   dividend yield is a warning sign.
4. **Prefer scale-free features**: returns and price ratios do not depend on the download date.
5. **Be most careful with long-run return levels**: compounded returns, terminal wealth and expected-return
   inputs are the most exposed.

## Limitations

- The faulty file is small: 20 stocks, of which 15 can be checked.
- The present-day test covers only dividends paid in 2015 and finds one confirmed case among 260 dividend
  payers. It shows that the error still occurs, not that it is common.
- Stocks in V2018 and V2026 were chosen with hindsight, so return *levels* are not estimates of what investors
  earned; only differences between versions are informative.
- The reference versions may share errors that no comparison between them can reveal, and individual dividends
  were not checked against company records. Nine errors have no assigned cause.
- The corrected AT&T return depends on the 1.324 factor from a public split history.
- The machine learning tests use at most 15 stocks and have limited power.

## How to run

Open the notebook in Colab with the badge above and choose *Runtime → Run all*. No GPU is needed, and all data
are downloaded from the fixed commits. The full notebook takes about two to three minutes. LightGBM and neural
network results can differ in the third decimal across library versions.

```bash
git clone https://github.com/asif1424/Hidden-Dividend-Errors-.git
cd Hidden-Dividend-Errors-
pip install -r requirements.txt
jupyter notebook Hidden_Dividend_Errors.ipynb
```

| Paper | Content | Notebook section |
|---|---|---|
| Table 1 | Data versions | 2 |
| Tables 2–3 | Disagreements and cutoffs | 3 |
| Tables 4–6, Fig. 1 | Timing and size of the errors | 4 |
| Table 7 | Current file and AT&T | 5 |
| Section 6 | Repair | 6 |
| Tables 8–9, Fig. 2 | Long-run returns and weights | 7 |
| Tables 10, D1, Fig. 3 | Strategies and machine learning | 8 |
| Table 11 | Download date | 9 |
| Table D2, Fig. 4 | Planted errors | 10 |
| Table 12, Fig. 5 | Data-version error bar | 11 |

## Repository contents

```
Hidden-Dividend-Errors-/
├── Hidden_Dividend_Errors.ipynb   complete analysis with all outputs
├── figures/                       the five figures of the paper
├── results/                       every printed table of the notebook, copied verbatim
├── requirements.txt
├── CITATION.cff
└── LICENSE
```

## Citation

```bibtex
@misc{rahaman2026hidden,
  author       = {Rahaman, Asifur},
  title        = {Hidden Dividend Errors in Public Stock Data: When Does the Data Version Change the Answer?},
  year         = {2026},
  howpublished = {\url{https://github.com/asif1424/Hidden-Dividend-Errors-}}
}
```

## Author

**Asifur Rahaman**: MSc Financial Engineering (WorldQuant University), BSc EEE (CUET), Founder of
[Quaiseek](https://quaiseek.com) · [GitHub](https://github.com/asif1424) ·
[LinkedIn](https://linkedin.com/in/asifurrahamanqai) · ORCID
[0009-0005-0653-7970](https://orcid.org/0009-0005-0653-7970)

## License

Code: [MIT](LICENSE). The data belong to their original distributors and are downloaded from their public
repositories at run time; none are redistributed here.
