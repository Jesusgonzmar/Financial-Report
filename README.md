# Volatility Modelling and Risk Management of Amazon (AMZN) Returns

[![CI](https://github.com/Jesusgonzmar/Financial-Report/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Jesusgonzmar/Financial-Report/actions/workflows/ci.yml)
![R](https://img.shields.io/badge/R-%E2%89%A5%204.1-276DC3)
![License](https://img.shields.io/badge/license-MIT-green)

An end-to-end financial econometrics project in **R** with a written report in **LaTeX**. It analyses the daily log returns of Amazon (AMZN) over 2019–2021: descriptive statistics, stationarity, ARMA and neural-network forecasting, GARCH volatility modelling, and Value at Risk (VaR) / Expected Shortfall (ES) estimation.

The full write-up is in [`report/main.tex`](report/main.tex) (compiled by CI as a downloadable PDF artefact).

## Key findings

| Topic | Finding |
|---|---|
| Distribution | Returns are stationary, with a mean statistically equal to zero, and **leptokurtic** (sstd shape ≈ 5.2); normality is rejected (Jarque–Bera). |
| Mean model | ARMA(1,1) beats MA(1) on AIC; a non-linear **NNAR(13,7)** achieves the lowest out-of-sample RMSE. |
| Volatility | Significant ARCH effects (ARCH-LM, lags 4–16). An ARMA(1,1)–sGARCH(1,1) with skewed Student-*t* innovations removes them; α₁ + β₁ = 0.9846, i.e. **highly persistent** volatility. |
| Risk (95%, 1 day) | VaR: Gaussian −3.06%, historical −2.90%, modified −2.93%. ES: Gaussian −3.87%, historical −4.21%, modified −4.20%. **Gaussian measures understate tail risk.** |

> These figures come from the original analysis run. The scripts regenerate every table and figure; small differences may appear on re-running (for instance in the neural-network results).

## Methodology

1. **Data**: adjusted close prices from Yahoo Finance via `quantmod`; log returns; chronological 80/20 train/test split.
2. **Descriptive analysis**: moments, Jarque–Bera, ADF, Ljung–Box, EACF.
3. **Mean models**: MA(1), ARMA(1,1), `auto.arima`, NNAR, compared out of sample by RMSE against a zero-forecast benchmark.
4. **Volatility**: Engle's ARCH-LM test, then ARMA(1,1)–sGARCH(1,1) (`rugarch`) with post-estimation diagnostics and a test of symmetry (H₀: ξ = 1).
5. **Risk**: Gaussian, historical and Cornish–Fisher VaR/ES; 500-day rolling window; exceedance check with the Kupiec test.

## Repository structure

```
.
├── R/
│   ├── 00_config.R          # parameters, data download/cache, helper functions
│   ├── 01_descriptive.R     # moments, normality, stationarity, EACF
│   ├── 02_mean_models.R     # ARMA, auto.arima, NNAR, forecast comparison
│   ├── 03_garch.R           # ARCH-LM, ARMA-sGARCH, diagnostics
│   ├── 04_risk.R            # static and rolling VaR/ES, Kupiec check
│   ├── install_packages.R   # installs the required packages
│   └── run_all.R            # runs the whole pipeline
├── report/
│   └── main.tex             # the report (figures/ and tables/ are created by `make analysis`)
├── outputs/                 # created by `make analysis` (CSV / text results)
├── data/                    # created on first run: local price cache (not versioned)
├── .github/workflows/ci.yml # parses R scripts and builds the PDF
├── CHANGELOG.md · CITATION.cff · SECURITY.md · CONTRIBUTING.md
├── Makefile
├── LICENSE
└── README.md
```

## Getting started

**Requirements:** R ≥ 4.1 and a LaTeX distribution with `latexmk` (TeX Live or MiKTeX).

```bash
git clone https://github.com/Jesusgonzmar/Financial-Report.git
cd Financial-Report

make install    # install the R packages
make analysis   # run the pipeline: downloads data, writes outputs/, figures and tables
make report     # compile report/main.pdf
```

Without `make`, run `Rscript R/install_packages.R`, then `Rscript R/run_all.R`, then `cd report && latexmk -pdf main.tex`. Run all commands from the repository root. The report compiles even before the analysis has been run; missing figures and tables are replaced by placeholders.

Prices are downloaded once and cached in `data/`. They are not committed because of Yahoo Finance's terms of use.

## Outputs

| File | Content |
|---|---|
| `outputs/descriptive_stats.csv`, `tests.csv`, `eacf.txt` | Moments, hypothesis tests, EACF table |
| `outputs/model_comparison.csv` | AIC, test-sample RMSE and MAE for each mean model |
| `outputs/arch_lm_arma_residuals.csv` | ARCH-LM test before GARCH |
| `outputs/garch_summary.txt`, `garch_coefficients.csv`, `garch_key_quantities.csv`, `garch_diagnostics.csv` | GARCH estimates, persistence, half-life, symmetry test, residual diagnostics |
| `outputs/var_es_static.csv`, `rolling_risk.csv`, `var_backtest_kupiec.csv` | Static and rolling VaR/ES and exceedance check |
| `outputs/session_info.txt` | R and package versions used |

## Limitations and possible extensions

- A single asset over a short window that includes the COVID-19 shock.
- Multi-step forecasts over the whole test sample; a rolling one-step-ahead evaluation (with a Diebold–Mariano test) would be more informative.
- Static VaR/ES are in sample, and the rolling VaR is not GARCH-based. Backtesting covers unconditional coverage only (no Christoffersen independence test).
- Extensions: EGARCH / GJR-GARCH, GARCH-filtered VaR and ES, multi-asset portfolios.

## References

- Acerbi, C. and Tasche, D. (2002). On the coherence of expected shortfall. *Journal of Banking & Finance*, 26(7).
- Artzner, P., Delbaen, F., Eber, J.-M. and Heath, D. (1999). Coherent measures of risk. *Mathematical Finance*, 9(3).
- Bollerslev, T. (1986). Generalized autoregressive conditional heteroskedasticity. *Journal of Econometrics*, 31(3).
- Engle, R. F. (1982). Autoregressive conditional heteroscedasticity with estimates of the variance of United Kingdom inflation. *Econometrica*, 50(4).
- Fernández, C. and Steel, M. F. J. (1998). On Bayesian modeling of fat tails and skewness. *JASA*, 93(441).
- Hyndman, R. J. and Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*, 3rd ed. OTexts.

The complete bibliography is in the report.

## Licence

Released under the [MIT Licence](LICENSE).
