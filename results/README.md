# Project Results

This section presents the main outputs of the Monte Carlo-based European option-pricing study across 12 large-cap Indian equities. It is organized into stock statistics, pricing accuracy, convergence behaviour, repeated-run stability, volatility analysis, and external numerical validation.

> **How to read the results:** The main Indian-equity experiment uses at-the-money European call options, a 32-day maturity, a 5.9337% risk-free rate, and a 1% relative pricing-error tolerance. Black–Scholes prices are used as the analytical benchmark.

## 1. Stock return and volatility summary

The table below summarizes the mean daily log return and annualized historical volatility calculated for the 12 selected stocks. Volatility is annualized using the 252-trading-day convention.

![Mean daily returns and annualized volatility](tables/01_stock_returns_volatility.png)

**Key observation:** Annualized volatility ranges from approximately 18.29% for ICICI Bank to 28.72% for Infosys in this sample.

## 2. Black–Scholes and Monte Carlo pricing comparison

Monte Carlo prices are compared with their Black–Scholes benchmarks at 100,000 simulation paths. RMSE and MAE are calculated from 30 independent pricing runs per stock.

![Black–Scholes and Monte Carlo pricing comparison](tables/02_black_scholes_mc_comparison.png)

**Key findings:**
- All 12 stocks have a Monte Carlo pricing error below 1% at 100,000 paths.
- The reported percentage error ranges from 0.1452% for HDFC Bank to 0.8142% for Reliance.
- RMSE and MAE summarize pricing variation over the 30 repeated runs; they are not the same as the percentage error from the single displayed Monte Carlo price.

## 3. Monte Carlo convergence behaviour

The convergence plot tracks the percentage difference between Monte Carlo prices and the Black–Scholes benchmark over the tested simulation counts, from 100 to 500,000 paths. The dashed horizontal line marks the 1% tolerance.

![Monte Carlo convergence across 12 NSE stocks](figures/01_monte_carlo_convergence_12_stocks.png)

The overall pattern shows that pricing errors generally become smaller as the number of paths increases. Individual curves are not necessarily monotonic because each estimate is affected by random sampling.

### Initial N* from the first convergence experiment

N* is the first tested path count at which the percentage error falls below 1% and remains below 1% for every larger tested path count.

| Stock | Initial N* |
|---|---:|
| TCS | 50,000 |
| Infosys | 75,000 |
| Reliance | 75,000 |
| HDFC Bank | 25,000 |
| Wipro | 25,000 |
| HCL Technologies | 25,000 |
| ICICI Bank | 5,000 |
| SBI | 20,000 |
| ONGC | 15,000 |
| NTPC | 20,000 |
| ITC | 40,000 |
| Hindustan Unilever | 5,000 |

These are results from the initial seeded convergence experiment. They should be distinguished from the median N* values obtained from the separate 20-run stability analysis below.

## 4. N* stability across 20 independent runs

The complete N* identification process was repeated 20 times per stock with different random seeds. The table reports the number of successful runs and the median, minimum, and maximum N* observed across those repetitions.

![N* stability validation across 20 independent runs](tables/03_nstar_stability_20_runs.png)

All 12 stocks completed 20 out of 20 stability runs. The median N* ranges from 12,500 paths for ITC to 40,000 paths for NTPC. The range between minimum and maximum N* demonstrates that the estimated simulation requirement can vary across random samples even when the stock parameters are unchanged.

### Additional stability statistics

The 25th and 75th percentiles describe the spread of the middle half of the observed N* values. The coefficient of variation (CV) expresses the standard deviation relative to the mean N*.

![Additional N* stability statistics](tables/04_nstar_additional_stability_statistics.png)

**Key observation:** Wipro has the lowest reported coefficient of variation (80.05%), while ICICI Bank has the highest (155.60%). The CV values indicate substantial run-to-run variability; a single N* estimate should therefore be interpreted with caution.

## 5. Relationship between volatility and median N*

The scatter plot compares each stock's annualized historical volatility with its median N* from the 20 independent stability runs.

![Annualized volatility versus median N*](figures/02_volatility_vs_median_nstar.png)

The Spearman rank-correlation analysis using median N* reports:

| Measure | Result |
|---|---:|
| Number of stocks | 12 |
| Spearman correlation (ρ) | 0.5918 |
| p-value | 0.0426 |
| Significance level | 0.05 |

This indicates a moderate positive monotonic association between historical volatility and median simulation requirement in the selected 12-stock sample. The association is statistically significant at the 5% level, but it does not establish causation or imply that volatility alone determines the number of paths required.

## 6. Numerical validation against previous studies

The notebook includes two separate numerical validation exercises. These are distinct from the main 12-stock Indian-equity experiment.

### 6.1 Jiang (2019) validation

The six assets shown below are AAPL, GOOG, KO, XOM, SPY, and DIA. The comparison presents the published Jiang prices alongside prices produced by the current implementation using the validation parameters.

![Numerical validation against Jiang (2019)](tables/05_jiang_validation.png)

### 6.2 Xiao (2023) validation

The six assets shown below are RUN, AMZN, SPOT, GOOG, META, and TSLA. The comparison reports the source study's percentage error alongside the error and pricing metrics calculated by the current implementation.

![Numerical validation against Xiao (2023)](tables/06_xiao_validation.png)

These exercises serve as numerical implementation checks. They should not be described as exact reproductions of the original studies' simulations unless the original simulation paths, random seeds, and complete settings are known.

## 7. Summary of the main findings

1. At 100,000 paths, all 12 selected Indian stocks have Monte Carlo call prices within 1% of their Black–Scholes benchmarks.
2. The initial N* varies from 5,000 to 75,000 paths across the 12 stocks.
3. Repeating the N* search 20 times reveals substantial sampling-related variation in the estimated simulation requirement.
4. The median-N* analysis finds a moderate positive association with annualized historical volatility (Spearman ρ = 0.5918, p = 0.0426).
5. The results support using convergence checks and repeated-run analysis when assessing Monte Carlo simulation requirements.

## Notes and limitations

- Black–Scholes is the analytical benchmark in the main experiment; the results are not a comparison against traded market option quotes.
- The main experiment studies at-the-money European call options with a 32-day maturity under a constant-volatility GBM model.
- N* depends on the tested simulation-count grid, the 1% tolerance, and random sampling.
- The volatility-correlation analysis uses only 12 stocks and should be interpreted as an association, not a causal relationship.
