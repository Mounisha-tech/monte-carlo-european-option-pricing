# Convergence Efficiency of Monte Carlo-Based European Option Pricing

**Institution:** School of Computer Science and Engineering, VIT-AP University, Amaravati, India  
**Project Guide:** Dr. Vasavi Sanikommu

## Overview

This project investigates the convergence efficiency of Monte Carlo simulation for pricing European call options across 12 large-cap Indian equities.

Monte Carlo price estimates are compared against analytical Black–Scholes prices to determine the number of simulation paths required to achieve a relative pricing error below 1%.

The study further examines the stability of simulation requirements through repeated experiments and investigates the relationship between historical stock volatility and the number of paths required for convergence.

## Research Objectives

- Implement Monte Carlo pricing of at-the-money European call options using Geometric Brownian Motion (GBM).
- Compare Monte Carlo estimates with Black–Scholes analytical prices.
- Analyze pricing errors across different simulation counts.
- Identify the minimum tested number of paths, **N\***, required to maintain pricing error below 1%.
- Evaluate the stability of N\* through 20 repeated convergence experiments per stock.
- Measure pricing-error variability through 30 independent pricing runs per stock.
- Investigate the relationship between annualized historical volatility and median N\*.
- Validate the numerical implementation against published examples discussed by Jiang and Xiao.

## Stocks Covered

The main experiment analyzes 12 Indian equities across four sectors.

| Sector | Companies |
|---|---|
| Information Technology | TCS, Infosys, Wipro, HCL Technologies |
| Banking | HDFC Bank, ICICI Bank, State Bank of India |
| Energy | Reliance Industries, ONGC, NTPC |
| Consumer Goods | Hindustan Unilever, ITC |

The dataset covers approximately two years of historical daily stock-price data, comprising 494 trading-day observations for each stock.

## Methodology

### 1. Historical Returns and Volatility

Daily logarithmic returns are calculated from historical closing prices as:

$$
R_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
$$

Annualized historical volatility is estimated using the 252-trading-day convention:

$$
\sigma = SD(R_t)\sqrt{252}
$$

Here, $SD$ represents the standard deviation of daily logarithmic returns.

The latest available closing price is used as the initial stock price, $S_0$. The strike price is set equal to the initial stock price, $K = S_0$, making the option at-the-money (ATM).

### 2. Risk-Neutral Geometric Brownian Motion

Terminal stock prices are simulated using the risk-neutral Geometric Brownian Motion (GBM) model:

$$
S_T = S_0\exp\left[\left(r-\frac{1}{2}\sigma^2\right)T+\sigma\sqrt{T}Z\right]
$$

where:

$$
Z \sim N(0,1)
$$

where:

- $S_0$ — Initial stock price
- $r$ — Risk-free interest rate
- $\sigma$ — Annualized historical volatility
- $T$ — Time to maturity (in years)
- $Z$ — Standard normal random variable

The risk-free interest rate is set at **5.9337%**, based on the yield to maturity (YTM) of the 91-day Government of India Treasury Bill, as reported in the Reserve Bank of India's auction results dated 28 October 2026 ([RBI source](https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=63877)).

### 3. Monte Carlo and Black–Scholes Pricing

**Black–Scholes Analytical Pricing :**

The Black–Scholes model is used to calculate the theoretical price of a European call option. This analytical price serves as the benchmark for evaluating the accuracy of the Monte Carlo estimates.

The Black–Scholes call option pricing formula is:

$$
C_{BS} = S_0N(d_1)-Ke^{-rT}N(d_2)
$$

where:

$$
d_1 = \frac{\ln(S_0/K)+(r+\frac{\sigma^2}{2})T}{\sigma\sqrt{T}}
$$

$$
d_2 = d_1-\sigma\sqrt{T}
$$

Here, $N(d_1)$ and $N(d_2)$ represent the cumulative distribution function of the standard normal distribution.

**Monte Carlo Option Pricing :**

The Monte Carlo estimate of a European call option price is calculated by discounting the average payoff across $N$ simulated terminal stock prices:

$$
C_{MC} = e^{-rT}\frac{1}{N}\sum_{i=1}^{N}\max(S_T^{(i)}-K,0)
$$

where:

- $C_{MC}$ — Monte Carlo estimated call option price
- $S_T^{(i)}$ — Simulated terminal stock price in the $i$-th simulation
- $K$ — Strike price
- $N$ — Number of simulation paths
- $e^{-rT}$ — Discount factor

**Pricing Error Evaluation :**

The Monte Carlo estimates are compared against the corresponding Black–Scholes analytical prices to assess pricing accuracy.

The absolute pricing error is calculated as:

$$
\text{Absolute Error} = |C_{MC}-C_{BS}|
$$

The percentage pricing error is calculated as:

$$
\text{Percentage Error} =
\frac{|C_{MC}-C_{BS}|}{C_{BS}}\times100
$$

These error measures are used to evaluate the accuracy and convergence of the Monte Carlo simulation relative to the Black–Scholes benchmark.
### 4. Convergence Analysis

The experiment evaluates 17 simulation counts:

```text
100, 500, 1,000, 5,000, 10,000, 15,000, 20,000, 25,000,
30,000, 40,000, 50,000, 75,000, 100,000, 200,000,
300,000, 400,000, 500,000
```

The convergence tolerance is set to **1% relative pricing error**.

N\* is defined as the first tested simulation count at which the percentage pricing error falls below 1% and remains below this threshold for all larger tested simulation counts.

### 5. Repeated-Run Analysis

Two separate repeated experiments are conducted:

**Pricing Error Analysis**
- 30 independent pricing runs per stock.
- Each run uses 100,000 simulation paths.
- RMSE and MAE are calculated against the Black–Scholes benchmark.

**N\* Stability Analysis**
- 20 independent convergence experiments per stock.
- Different random seeds are used across runs.
- Median, minimum, maximum, standard deviation, percentiles, and coefficient of variation are evaluated.

### 6. Volatility Association

Spearman's rank correlation is used to examine the relationship between annualized historical volatility and median N\* across the 12 stocks.

| Statistical Measure | Result |
|---|---:|
| Number of stocks | 12 |
| Spearman correlation (ρ) | 0.5918 |
| p-value | 0.0426 |
| Significance level | 0.05 |

The results indicate a moderate positive monotonic association between historical volatility and median simulation requirements. This relationship does not establish causation.

## Main Experiment Parameters

| Parameter | Value |
|---|---:|
| Option Type | European Call |
| Moneyness | At-the-Money (K = S₀) |
| Time to Maturity | 32/365 years |
| Risk-Free Rate | 5.9337% |
| Pricing Error Tolerance | 1% |
| Candidate Simulation Counts | 17 |
| Simulation Count Range | 100–500,000 |
| Independent Pricing Runs | 30 per stock |
| N\* Stability Runs | 20 per stock |
| Annualization Convention | 252 trading days |

## Key Findings

- All 12 stocks achieve Monte Carlo pricing errors below 1% at 100,000 simulation paths.
- The reported pricing errors range from 0.1452% for HDFC Bank to 0.8142% for Reliance.
- Initial N\* values range from 5,000 to 75,000 paths across the selected stocks.
- Median N\* from the 20 repeated experiments ranges from 12,500 paths for ITC to 40,000 paths for NTPC.
- The coefficient of variation of N\* ranges from 80.05% for Wipro to 155.60% for ICICI Bank, indicating substantial run-to-run variability.
- The median-N\* Spearman analysis reports a correlation of 0.5918 with a p-value of 0.0426.
- Pricing errors generally decrease as the simulation count increases, although individual estimates may fluctuate because of random sampling.

## Numerical Validation

The final notebook includes two additional numerical validation exercises, separate from the main Indian-equity experiment.

**Jiang (2019) Validation**

Six cases are examined: AAPL, GOOG, KO, XOM, SPY, and DIA. The validation compares the published results with independent Monte Carlo and Black–Scholes calculations using the corresponding model parameters.

**Xiao (2023) Validation**

Six cases are examined: RUN, AMZN, SPOT, GOOG, META, and TSLA. Historical adjusted closing prices are retrieved through Yahoo Finance using `yfinance`, and the resulting option prices are compared with the reported study results.

These are numerical validation exercises rather than exact reproductions of the original studies' simulation settings.

## Results and Visualizations

Detailed numerical results, comparison tables, and visualizations are available in the [Results directory](results/README.md).

### Monte Carlo Convergence

![Monte Carlo convergence across 12 stocks](results/figures/monte_carlo_convergence_12_stocks.png)

### Volatility vs. Median N\*

![Annualized volatility versus median N-star](results/figures/volatility_vs_median_nstar.png)

The Results section includes stock volatility statistics, Black–Scholes and Monte Carlo price comparisons, initial N\* values, repeated-run stability statistics, Spearman correlation analysis, and Jiang and Xiao validation tables.

## Repository Structure

```text
monte-carlo-european-option-pricing/
│
├── data/
│   ├── Indian_Stocks_Data/
│   │   ├── TCS.csv
│   │   ├── Infosys.csv
│   │   ├── Wipro.csv
│   │   ├── HCL_Tech.csv
│   │   ├── HDFC_Bank.csv
│   │   ├── ICICI_Bank.csv
│   │   ├── SBI.csv
│   │   ├── Reliance.csv
│   │   ├── ONGC.csv
│   │   ├── NTPC.csv
│   │   ├── HUL.csv
│   │   └── ITC.csv
│   └── README.md
│
├── notebooks/
│   └── MCS_with_Jiang_Xiao_Validation.ipynb
│
├── results/
│   ├── figures/
|   |   ├──list_of_figures.txt
│   │   ├── monte_carlo_convergence_12_stocks.png
│   │   └── volatility_vs_median_nstar.png
│   └── README.md
│
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run

The final project notebook is designed to run in **Google Colab**.

### 1. Clone the Repository

```bash
git clone https://github.com/Mounisha-tech/monte-carlo-european-option-pricing.git
```

### 2. Prepare the Dataset Archive

The 12 CSV files are included in `data/Indian_Stocks_Data/`.

The notebook's first cell prompts for a ZIP archive named `Indian_Stocks_Data.zip`. Generate this archive from the repository root using:

```python
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

data_dir = Path("data/Indian_Stocks_Data")

with ZipFile("Indian_Stocks_Data.zip", "w", ZIP_DEFLATED) as archive:
    for csv_file in sorted(data_dir.glob("*.csv")):
        archive.write(csv_file, arcname=csv_file.name)
```

The ZIP should contain the 12 CSV files directly at its root, without an extra parent directory.

### 3. Open the Notebook

Open `notebooks/MCS_with_Jiang_Xiao_Validation.ipynb` in Google Colab.

### 4. Upload the Dataset

Run the first notebook cell and upload the generated `Indian_Stocks_Data.zip` archive. The notebook extracts the files into `/content/indian_stocks/`.

### 5. Execute the Analysis

Run the remaining notebook cells in sequence to perform stock analysis, option pricing, convergence experiments, repeated-run validation, and numerical comparisons.

The Xiao validation section uses `yfinance` to retrieve historical data for its validation tickers.

## Dependencies

The project uses the following Python libraries:

```text
numpy
pandas
scipy
matplotlib
yfinance
```

Install them using:

```bash
pip install -r requirements.txt
```

Google Colab provides the notebook execution environment and its file-upload functionality.

## Limitations

- Black–Scholes prices serve as the analytical benchmark; the main experiment does not compare prices against actual traded option quotes.
- The main pricing model assumes constant volatility and follows a Geometric Brownian Motion framework.
- The main analysis is limited to at-the-money European call options with a 32-day maturity.
- Historical volatility may not accurately represent future market expectations.
- N\* depends on the selected simulation-count grid, error tolerance, and random seed.
- The volatility association is based on only 12 stocks and should not be interpreted as a causal relationship.

## Future Work

Potential extensions include:

- Studying in-the-money, at-the-money, and out-of-the-money options.
- Evaluating different option maturities and volatility estimation windows.
- Applying variance-reduction methods such as antithetic variates, control variates, and quasi-Monte Carlo.
- Exploring American-style options using the Longstaff–Schwartz method.
- Investigating stochastic-volatility and jump-diffusion models.
- Developing an interactive dashboard for estimating simulation requirements from user-provided stock data.

## Team

- **Mounisha Vuppu** (23BCE8232)
- **Navya Ala** (23BCE9536)
- **Sanjana Nalam** (23BCE8188)
- **Mausumi Kommineni** (23BCE8048)

**Project Guide:** Dr. Vasavi Sanikommu  
**Institution:** VIT-AP University, Amaravati, India.

## References

1. F. Black and M. Scholes, "The Pricing of Options and Corporate Liabilities," *Journal of Political Economy*, vol. 81, no. 3, pp. 637–654, 1973.
2. P. Boyle, "Options: A Monte Carlo Approach," *Journal of Financial Economics*, 1977. https://doi.org/10.1016/0304-405X(77)90005-8
3. P. Boyle, M. Broadie, and P. Glasserman, "Monte Carlo Methods for Security Pricing," *Journal of Economic Dynamics and Control*, vol. 21, no. 8–9, pp. 1267–1321, 1997.
4. P. Glasserman, *Monte Carlo Methods in Financial Engineering*, Springer, 2004. https://doi.org/10.1007/978-0-387-21617-1
5. P. Hörfelt, "On the Error in the Monte Carlo Pricing of Some Familiar European Path-Dependent Options," *Mathematical Finance*, vol. 15, no. 2, pp. 345–357, 2005. https://doi.org/10.1111/j.0960-1627.2005.00222.x
6. Q. Jiang, "Comparison of Black-Scholes Model and Monte-Carlo Simulation on Stock Price Modeling," in *Proceedings of the 2019 International Conference on Economic Management and Cultural Industry*, 2019, pp. 135–137. https://doi.org/10.2991/aebmr.k.191217.025
7. Y. Xiao, "Option Pricing Based on Black-Scholes Model, Monte Carlo Method and Binomial Tree Model," *BCP Business & Management*, vol. 38, pp. 3411–3416, 2023. https://doi.org/10.54691/bcpbm.v38i.4315

## License

No open-source license has been specified. Unless a license is added, standard copyright restrictions apply.
