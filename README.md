# Convergence Efficiency of Monte Carlo-Based European Option Pricing

**Repository:** [`monte-carlo-european-option-pricing`](https://github.com/Mounisha-tech/monte-carlo-european-option-pricing)  
**Project type:** B.Tech Capstone Project  
**Institution:** School of Computer Science and Engineering, VIT-AP University, Amaravati, India  
**Project guide:** Dr. Vasavi Sanikommu

## Overview

This project studies how efficiently Monte Carlo simulation prices European call options for 12 large-cap Indian equities. Monte Carlo estimates are compared with the analytical Black–Scholes price, and the analysis estimates how many simulation paths are required for the relative pricing error to fall below a 1% tolerance.

Beyond a single convergence run, the project repeats the pricing and convergence experiments with different random seeds. This helps examine how much the estimated simulation requirement changes because of random sampling, and whether historical stock volatility is associated with the typical number of paths required.

## Research objectives

- Implement Monte Carlo pricing of at-the-money European call options using Geometric Brownian Motion (GBM).
- Use Black–Scholes option prices as the analytical benchmark for the main experiment.
- Track Monte Carlo pricing error over a predefined range of simulation counts.
- Identify the minimum tested number of paths, **N\***, that satisfies the 1% error tolerance and continues to satisfy it at every larger tested path count.
- Assess the variability of N\* across 20 independent convergence experiments per stock.
- Evaluate pricing-error variability with 30 independent pricing runs per stock at 100,000 paths.
- Study the relationship between annualized historical volatility and the median N\*.
- Validate the numerical implementation against published examples discussed by Jiang and Xiao.

## Stocks covered

The main experiment uses 12 Indian equities from four broad sectors:

| Sector | Companies |
|---|---|
| Information Technology | TCS, Infosys, Wipro, HCL Technologies |
| Banking | HDFC Bank, ICICI Bank, State Bank of India (SBI) |
| Energy | Reliance Industries, ONGC, NTPC |
| Consumer Goods | Hindustan Unilever, ITC |

The capstone report describes approximately two years of historical daily price data, representing 494 trading-day observations per stock.

## Methodology

### 1. Historical returns and volatility

For each stock, daily logarithmic returns are calculated as:

\[
R_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
\]

Annualized historical volatility is estimated using the 252-trading-day convention:

\[
\sigma = \operatorname{Std}(R_t)\sqrt{252}
\]

The latest available closing price is used as the spot price, \(S_0\). The strike price is set equal to spot, \(K=S_0\), making the main experiment at-the-money (ATM).

### 2. Risk-neutral Geometric Brownian Motion

The final project notebook simulates terminal stock prices using the risk-neutral GBM expression:

\[
S_T = S_0\exp\left[\left(r-\frac{1}{2}\sigma^2\right)T + \sigma\sqrt{T}Z\right],
\qquad Z\sim\mathcal{N}(0,1)
\]

where \(r\) is the risk-free rate, \(\sigma\) is annualized historical volatility, \(T\) is time to maturity in years, and \(Z\) is a standard normal random variable.

### 3. Monte Carlo and Black–Scholes pricing

The Monte Carlo estimate for a European call option is the discounted average payoff:

\[
C_{MC}=e^{-rT}\frac{1}{N}\sum_{i=1}^{N}\max\left(S_T^{(i)}-K,0\right)
\]

The corresponding Black–Scholes analytical call price is calculated using the same main-experiment option and market parameters. The absolute and percentage differences between the Monte Carlo and Black–Scholes prices are then measured.

### 4. Convergence criterion

The main experiment tests the following simulation counts:

```text
100, 500, 1,000, 5,000, 10,000, 15,000, 20,000, 25,000,
30,000, 40,000, 50,000, 75,000, 100,000, 200,000,
300,000, 400,000, 500,000
```

The tolerance is **1% relative pricing error**. N\* is defined as the first tested simulation count for which the percentage error is below 1% and remains below 1% for all larger tested counts. This persistence condition avoids choosing a path count that happens to pass the tolerance in only one isolated run of the candidate grid.

### 5. Repeated-run analysis

Two separate repeated experiments are performed:

- **Pricing-error analysis:** 30 pricing runs per stock, each using 100,000 paths and a different seed. RMSE and MAE are calculated against the Black–Scholes benchmark.
- **N\* stability analysis:** the complete N\* identification process is repeated 20 times per stock with different seeds. Median, minimum, maximum, standard deviation, 25th percentile, 75th percentile, and coefficient of variation are reported.

### 6. Volatility association

Spearman's rank correlation is calculated between annualized historical volatility and median N\* across the 12 stocks. The reported result is:

| Measure | Result |
|---|---:|
| Number of stocks | 12 |
| Spearman correlation (\(\rho\)) | 0.5918 |
| p-value | 0.0426 |
| Significance level | 0.05 |

This indicates a moderate positive monotonic association in the selected sample. It does **not** establish that volatility alone causes higher simulation requirements.

## Main experiment settings

| Parameter | Setting |
|---|---:|
| Option | European call |
| Moneyness | At-the-money (\(K=S_0\)) |
| Time to maturity | \(32/365\) years |
| Risk-free rate | 5.9337% |
| Error tolerance | 1% relative error |
| Candidate simulation counts | 17 values, 100 to 500,000 |
| Independent pricing runs | 30 per stock at 100,000 paths |
| N\* stability runs | 20 per stock |
| Annualization convention | 252 trading days |

## Key findings reported in the capstone

- At 100,000 paths, all 12 stocks have Monte Carlo prices within 1% relative error of their Black–Scholes benchmarks. The reported errors range from 0.1452% for HDFC Bank to 0.8142% for Reliance.
- In the initial convergence run, N\* ranges from 5,000 paths for ICICI Bank and Hindustan Unilever to 75,000 paths for Infosys and Reliance.
- Across the 20 repeated N\* experiments, median N\* ranges from 12,500 paths for ITC to 40,000 paths for NTPC.
- The coefficient of variation of N\* ranges from 80.05% for Wipro to 155.60% for ICICI Bank, demonstrating that the estimated path requirement can vary substantially across random samples.
- The median-N\* Spearman analysis reports \(\rho=0.5918\) and \(p=0.0426\). This is statistically significant at the 5% level for this 12-stock sample, but it is an association rather than a causal result.
- Convergence errors generally decrease as the number of paths increases, but individual values need not decline monotonically because of random sampling.

## Numerical validation sections

The final notebook contains two additional numerical validation exercises separate from the 12-stock Indian-equity experiment:

- **Jiang validation:** six published cases (AAPL, GOOG, KO, XOM, SPY, and DIA), using the dividend-adjusted Black–Scholes and risk-neutral Monte Carlo formulas. The notebook uses 1,000,000 paths and a fixed seed for its independent Monte Carlo validation run. The published path count and seed are not reported, so this is a comparison, not an exact replication.
- **Xiao validation:** six cases (RUN, AMZN, SPOT, GOOG, META, and TSLA). The notebook obtains adjusted closing prices from Yahoo Finance for July 20, 2022 through October 20, 2022, uses the reported 5.34% LIBOR rate and one-year horizon, and runs an independent 1,000,000-path Monte Carlo estimate with a fixed seed. This is also a numerical validation rather than an exact reproduction of the original simulation settings.

## Repository structure

```text
monte-carlo-european-option-pricing/
├── data/
│   └── README.md
├── notebooks/
│   └── MCS_with_Jiang_Xiao_Validation.ipynb
├── results/
│   └── README.md
├── .gitignore
├── requirements.txt
└── README.md
```

## How to run

The final notebook is designed to run in **Google Colab**.

1. Open `notebooks/MCS_with_Jiang_Xiao_Validation.ipynb` in Google Colab.
2. Run the first cell and upload `Indian_Stocks_Data.zip` when prompted.
3. Run the subsequent cells in order. The notebook extracts the archive to `/content/indian_stocks/` and loads the 12 stock CSV files.
4. The Xiao validation section uses `yfinance` to retrieve the historical adjusted-close data for its six validation tickers.

The main stock archive is not included in this repository. The main data-loading code reads the `Close` field from CSV files with a two-row header; an inline comment in the notebook describes this as adjusted closing prices, but the selected field is `Close`, not `Adj Close`. Please check the original dataset's source and redistribution terms before publishing or sharing the archive.

## Dependencies

- Python 3
- NumPy
- Pandas
- SciPy
- Matplotlib
- yfinance (for the Xiao validation section)
- Google Colab (for the notebook's file-upload cell and hosted execution)

Install the Python packages in a compatible environment with:

```bash
pip install -r requirements.txt
```

The first notebook cell imports `google.colab.files`; local Jupyter users will need to adapt that upload step and the `/content/` paths before running the notebook outside Colab.

## Outputs

The notebook generates result tables and figures during execution, including:

- Stock volatility estimates.
- The 12-stock Monte Carlo and Black–Scholes price comparison.
- Initial N\* values across the 12 stocks.
- The 20-run N\* stability table and additional stability statistics.
- The Monte Carlo convergence plot.
- The volatility-versus-median-N\* scatter plot.
- Jiang and Xiao numerical validation comparison tables.

Reviewed figures and tables can be added to `results/`. Generated CSV and PNG files are ignored by default until selected for publication.

## Limitations

- The Black–Scholes value is the analytical benchmark; the main study does not compare the estimates with traded option quotes.
- The main pricing experiment uses historical volatility in a constant-volatility GBM framework and does not include a dividend yield.
- The main experiment is limited to at-the-money European call options with a 32-day maturity.
- N\* depends on the selected candidate simulation-count grid, the 1% tolerance, and the random seed.
- The volatility analysis covers only 12 stocks. Its correlation result should not be generalized as a causal relationship.
- The Jiang and Xiao sections are independent numerical validation exercises; their simulation paths and seeds are not fully documented in the cited studies.

## Future work

Potential extensions described in the capstone include examining different option moneyness levels, applying variance-reduction methods such as antithetic variates, control variates, and quasi-Monte Carlo, studying American-style options using least-squares Monte Carlo, testing stochastic-volatility or jump-diffusion models, and developing a dashboard for user-supplied price histories and simulation-requirement estimates.

## Team

- **Mounisha Vuppu** (23BCE8232)
- **Sanjana Nalam** (23BCE8188)
- **Navya Ala** (23BCE9536)
- **Mausumi Kommineni** (23BCE8048)

**Project Guide:** Dr. Vasavi Sanikommu  
**School:** School of Computer Science and Engineering, VIT-AP University, Amaravati, India

## References

1. F. Black and M. Scholes, “The Pricing of Options and Corporate Liabilities,” *Journal of Political Economy*, vol. 81, no. 3, pp. 637–654, 1973.
2. P. Boyle, “Options: A Monte Carlo approach,” *Journal of Financial Economics*, 1977. https://doi.org/10.1016/0304-405X(77)90005-8
3. P. Boyle, M. Broadie, and P. Glasserman, “Monte Carlo methods for security pricing,” *Journal of Economic Dynamics and Control*, vol. 21, no. 8–9, pp. 1267–1321, 1997.
4. P. Glasserman, *Monte Carlo Methods in Financial Engineering*. Springer, 2004. https://doi.org/10.1007/978-0-387-21617-1
5. P. Hörfelt, “On the error in the Monte Carlo pricing of some familiar European path-dependent options,” *Mathematical Finance*, vol. 15, no. 2, pp. 345–357, 2005. https://doi.org/10.1111/j.0960-1627.2005.00222.x
6. Q. Jiang, “Comparison of Black-Scholes Model and Monte-Carlo Simulation on Stock Price Modeling,” in *Proc. 2019 International Conference on Economic Management and Cultural Industry*, 2019, pp. 135–137. https://doi.org/10.2991/aebmr.k.191217.025
7. Y. Xiao, “Option Pricing Based on Black-Scholes Model, Monte Carlo Method and Binomial Tree Model,” *BCP Business & Management*, vol. 38, pp. 3411–3416, 2023. https://doi.org/10.54691/bcpbm.v38i.4315

## License

No open-source license has been added. Unless a license is specified, standard copyright restrictions apply.