# Project Results

This section presents the main outputs of the Monte Carlo-based European option-pricing study across 12 large-cap Indian equities. The results are grouped into stock statistics, pricing accuracy, convergence behaviour, repeated-run stability, volatility analysis, and numerical validation.

> **Main experiment setup:** At-the-money European call options; maturity of 32/365 years; risk-free rate of 5.9337%; 1% relative pricing-error tolerance; 17 tested simulation counts from 100 to 500,000.

## 1. Stock return and volatility summary

Daily log returns are summarized using the mean daily return. Volatility is annualized using the 252-trading-day convention.

| Stock | Mean daily return | Annualized volatility |
|---|---:|---:|
| HCL Technologies | -0.000253 | 0.283510 |
| Infosys | -0.000701 | 0.287199 |
| Hindustan Unilever | -0.000544 | 0.206575 |
| ONGC | -0.000175 | 0.241337 |
| TCS | -0.000788 | 0.259698 |
| HDFC Bank | -0.000398 | 0.197984 |
| NTPC | -0.000443 | 0.211310 |
| ITC | -0.001001 | 0.196871 |
| ICICI Bank | 0.000193 | 0.182851 |
| Wipro | -0.000514 | 0.265861 |
| Reliance | -0.000265 | 0.210529 |
| SBI | 0.000397 | 0.218529 |

**Observation:** Annualized historical volatility ranges from approximately 18.29% for ICICI Bank to 28.72% for Infosys.

## 2. Black–Scholes and Monte Carlo pricing comparison

The Monte Carlo estimates below are compared with Black–Scholes analytical prices at 100,000 simulation paths. RMSE and MAE are computed from 30 independent pricing runs per stock.

| Stock | Spot (S₀) | Strike (K) | Volatility | BS price | MC price | Error (%) | RMSE (30 runs) | MAE (30 runs) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| TCS | 2502.60 | 2502.60 | 0.2597 | 83.2208 | 83.0076 | 0.2562 | 0.4028 | 0.2908 |
| Infosys | 1158.46 | 1158.46 | 0.2872 | 42.2659 | 42.5382 | 0.6443 | 0.2064 | 0.1498 |
| Reliance | 1164.90 | 1164.90 | 0.2105 | 32.0122 | 31.7516 | 0.8142 | 0.1530 | 0.1115 |
| HDFC Bank | 692.80 | 692.80 | 0.1980 | 18.0189 | 18.0450 | 0.1452 | 0.0881 | 0.0660 |
| Wipro | 198.31 | 198.31 | 0.2659 | 6.7381 | 6.7645 | 0.3923 | 0.0340 | 0.0260 |
| HCL Technologies | 1428.10 | 1428.10 | 0.2835 | 51.4845 | 51.3828 | 0.1975 | 0.2642 | 0.2047 |
| ICICI Bank | 1398.00 | 1398.00 | 0.1829 | 33.8793 | 33.8108 | 0.2022 | 0.1794 | 0.1378 |
| SBI | 961.85 | 961.85 | 0.2185 | 27.3353 | 27.2681 | 0.2459 | 0.1423 | 0.1071 |
| ONGC | 217.71 | 217.71 | 0.2413 | 6.7702 | 6.7550 | 0.2243 | 0.0360 | 0.0271 |
| NTPC | 313.25 | 313.25 | 0.2113 | 8.6371 | 8.6186 | 0.2142 | 0.0451 | 0.0332 |
| ITC | 265.60 | 265.60 | 0.1969 | 6.8732 | 6.8864 | 0.1920 | 0.0357 | 0.0264 |
| Hindustan Unilever | 1847.08 | 1847.08 | 0.2066 | 49.9019 | 49.8062 | 0.1916 | 0.2600 | 0.1921 |

**Key findings:**
- All 12 stocks have Monte Carlo pricing errors below 1% at 100,000 paths.
- The displayed error ranges from 0.1452% for HDFC Bank to 0.8142% for Reliance.
- RMSE and MAE summarize variability across the 30 repeated pricing runs; they are different from the percentage error of the displayed Monte Carlo estimate.

## 3. Monte Carlo convergence behaviour

The convergence plot tracks percentage pricing error against the number of simulation paths for all 12 stocks. The dashed horizontal line marks the 1% error tolerance.

![Monte Carlo convergence across 12 NSE stocks](figures/monte_carlo_convergence_12_stocks.png)

The errors generally decrease as the number of paths increases. Individual curves are not necessarily monotonic because of random sampling variation.

### Initial N* from the first convergence experiment

N* is the first tested path count at which the percentage error falls below 1% and remains below 1% for all larger tested path counts.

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

These values come from the initial seeded convergence experiment. They are distinct from the median N* values calculated from the separate 20-run stability analysis.

## 4. N* stability across 20 independent runs

The complete N* identification process was repeated 20 times per stock with different random seeds. The following table reports successful runs, median N*, minimum N*, maximum N*, and standard deviation.

| Stock | Successful runs | Median N* | Minimum N* | Maximum N* | Std. dev. of N* |
|---|---:|---:|---:|---:|---:|
| TCS | 20/20 | 15,000 | 5,000 | 200,000 | 43,440.824844 |
| Infosys | 20/20 | 20,000 | 5,000 | 75,000 | 20,918.073273 |
| Reliance | 20/20 | 15,000 | 1,000 | 100,000 | 23,489.023192 |
| HDFC Bank | 20/20 | 15,000 | 5,000 | 200,000 | 45,814.270358 |
| Wipro | 20/20 | 20,000 | 5,000 | 75,000 | 20,812.445669 |
| HCL Technologies | 20/20 | 25,000 | 5,000 | 200,000 | 55,807.469789 |
| ICICI Bank | 20/20 | 15,000 | 5,000 | 200,000 | 43,957.964370 |
| SBI | 20/20 | 20,000 | 1,000 | 200,000 | 65,882.351283 |
| ONGC | 20/20 | 15,000 | 5,000 | 100,000 | 26,924.602328 |
| NTPC | 20/20 | 40,000 | 5,000 | 200,000 | 43,536.886962 |
| ITC | 20/20 | 12,500 | 5,000 | 75,000 | 18,609.561775 |
| Hindustan Unilever | 20/20 | 17,500 | 1,000 | 75,000 | 18,899.387347 |

All 12 stocks completed all 20 stability runs. Median N* ranges from 12,500 paths for ITC to 40,000 paths for NTPC. The difference between minimum and maximum N* shows that the estimated path requirement can vary across random samples even when stock parameters remain unchanged.

### Additional stability statistics

The 25th and 75th percentiles describe the middle half of the observed N* values. The coefficient of variation (CV) is expressed as a percentage.

| Stock | Median N* | 25th percentile | 75th percentile | Coeffecient of Variation (%) |
|---|---:|---:|---:|---:|
| TCS | 15,000 | 13,750 | 30,000 | 137.91 |
| Infosys | 20,000 | 10,000 | 32,500 | 81.24 |
| Reliance | 15,000 | 8,750 | 32,500 | 97.67 |
| HDFC Bank | 15,000 | 10,000 | 35,000 | 134.75 |
| Wipro | 20,000 | 10,000 | 32,500 | 80.05 |
| HCL Technologies | 25,000 | 15,000 | 42,500 | 131.31 |
| ICICI Bank | 15,000 | 10,000 | 20,000 | 155.60 |
| SBI | 20,000 | 15,000 | 50,000 | 124.78 |
| ONGC | 15,000 | 10,000 | 28,750 | 98.81 |
| NTPC | 40,000 | 22,500 | 50,000 | 93.13 |
| ITC | 12,500 | 5,000 | 21,250 | 97.95 |
| Hindustan Unilever | 17,500 | 10,000 | 25,000 | 84.56 |

**Observation:** Wipro has the lowest reported Coeffecient of Variation (80.05%), whereas ICICI Bank has the highest (155.60%). The values show substantial run-to-run variability, so a single N* estimate should be interpreted with caution.

## 5. Relationship between volatility and median N*

The scatter plot compares each stock's annualized historical volatility with its median N* from the 20 independent stability runs.

![Annualized volatility versus median N*](figures/volatility_vs_median_nstar.png)

The Spearman rank-correlation analysis using median N* reports:

| Measure | Result |
|---|---:|
| Number of stocks | 12 |
| Spearman correlation (ρ) | 0.5918 |
| p-value | 0.0426 |
| Significance level | 0.05 |

This indicates a moderate positive monotonic association between historical volatility and median simulation requirement in the selected 12-stock sample. The association is statistically significant at the 5% level, but it does not establish causation or imply that volatility alone determines the number of paths required.

## 6. Numerical validation against previous studies

The notebook contains two numerical validation exercises that are separate from the main 12-stock Indian-equity experiment.

### 6.1 Jiang et al. (2019) validation

The table compares six financial assets (AAPL, GOOG, KO, XOM, SPY, and DIA) with the values reported in Jiang et al. (2019).

| Ticker | Stock price (S) | Strike (K) | Volatility | Dividend yield | Jiang MC | Jiang BS | Our MC | Our BS | MC difference vs Jiang (%) | BS difference vs Jiang (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| AAPL | 156.30 | 155.0 | 0.2657 | 0.0143 | 17.67758 | 17.626 | 17.53153 | 17.53259 | 0.8262 | 0.5300 |
| GOOG | 1070.00 | 1070.0 | 0.2578 | 0.0000 | 120.73450 | 122.932 | 121.43095 | 121.44335 | 0.5768 | 1.2110 |
| KO | 46.76 | 47.0 | 0.1483 | 0.0341 | 2.34684 | 2.400 | 2.35325 | 2.35345 | 0.2732 | 1.9396 |
| XOM | 70.46 | 72.5 | 0.1908 | 0.0400 | 3.96718 | 3.873 | 3.85633 | 3.85502 | 2.7941 | 0.4642 |
| SPY | 262.62 | 263.0 | 0.1721 | 0.0169 | 18.24806 | 18.683 | 18.34320 | 18.34685 | 0.5214 | 1.7992 |
| DIA | 243.77 | 245.0 | 0.1696 | 0.0267 | 15.06899 | 15.304 | 15.16342 | 15.16540 | 0.6266 | 0.9057 |

### 6.2 Xiao (2023) validation

The table compares six stocks (RUN, AMZN, SPOT, GOOG, META, and TSLA) using volatility values and pricing outputs shown in the validation results.

| Stock | Volatility (σ) | Xiao error (%) | Our error (%) | Our BS price | Our MC price | Absolute error | Standard error | S₀ / K |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RUN | 0.8929 | 0.0429 | 0.1877 | 7.1235 | 7.1368 | 0.0134 | 0.0188 | 19.6600 |
| AMZN | 0.4523 | 0.0465 | 0.0285 | 23.2172 | 23.2238 | 0.0066 | 0.0421 | 115.2500 |
| SPOT | 0.5227 | 0.0457 | 0.0496 | 19.9894 | 19.9993 | 0.0099 | 0.0384 | 87.7400 |
| GOOG | 0.3518 | 0.0480 | 0.0023 | 16.2879 | 16.2882 | 0.0004 | 0.0270 | 99.5868 |
| META | 0.4794 | 0.0462 | 0.0361 | 27.5738 | 27.5837 | 0.0099 | 0.0511 | 130.2822 |
| TSLA | 0.5634 | 0.0452 | 0.0633 | 50.3698 | 50.4017 | 0.0319 | 0.1002 | 207.2800 |

These are numerical validation comparisons. They should not be described as exact replications of the original studies' simulations unless the original simulation paths, random seeds, and complete settings are known.

## 7. Summary of the main findings

1. At 100,000 paths, all 12 selected Indian stocks have Monte Carlo call prices within 1% of their Black–Scholes benchmarks.
2. Initial N* varies from 5,000 to 75,000 paths across the 12 stocks.
3. Repeating the N* search 20 times reveals substantial sampling-related variation in the estimated simulation requirement.
4. The median-N* analysis finds a moderate positive association with annualized historical volatility (Spearman ρ = 0.5918, p = 0.0426).
5. The results support using convergence checks and repeated-run analysis when assessing Monte Carlo simulation requirements.

## Notes and limitations

- Black–Scholes is the analytical benchmark in the main experiment; the results are not a comparison against traded option quotes.
- The main experiment studies at-the-money European call options with a 32-day maturity under a constant-volatility GBM model.
- N* depends on the tested simulation-count grid, the 1% tolerance, and random sampling.
- The volatility-correlation analysis uses only 12 stocks and should be interpreted as an association, not a causal relationship.
