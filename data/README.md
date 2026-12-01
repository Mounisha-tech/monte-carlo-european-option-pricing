# Historical Stock Price Dataset

## Overview

This directory contains the historical stock-price data used in the Monte Carlo-based European option-pricing analysis of 12 large-cap Indian equities.

The dataset covers four major market sectors and is used to estimate daily log returns, annualized volatility, and the parameters required for the Monte Carlo and Black–Scholes pricing models.

According to the capstone report, the dataset contains approximately two years of historical daily price observations, with **494 trading-day observations per stock**.

## Dataset Structure

The CSV files are organized under `data/Indian_Stocks_Data/`.

| Sector | Company | Dataset File |
|---|---|---|
| Information Technology | TCS | `TCS.csv` |
| Information Technology | Infosys | `Infosys.csv` |
| Information Technology | Wipro | `Wipro.csv` |
| Information Technology | HCL Technologies | `HCL_Tech.csv` |
| Banking | HDFC Bank | `HDFC_Bank.csv` |
| Banking | ICICI Bank | `ICICI_Bank.csv` |
| Banking | State Bank of India | `SBI.csv` |
| Energy | Reliance Industries | `Reliance.csv` |
| Energy | ONGC | `ONGC.csv` |
| Energy | NTPC | `NTPC.csv` |
| Consumer Goods | Hindustan Unilever | `HUL.csv` |
| Consumer Goods | ITC | `ITC.csv` |

## Data Format and Preprocessing

The CSV files use a two-level column header, with the date stored in the first column.

The main implementation loads the files using Pandas:

```python
df = pd.read_csv(
    file,
    header=[0, 1],
    index_col=0,
    parse_dates=True
)

close = df["Close"].iloc[:, 0]
```

The selected `Close` values are used to calculate daily logarithmic returns:

\[
R_t = \ln\left(\frac{P_t}{P_{t-1}}\right)
\]

Annualized historical volatility is then estimated using the 252-trading-day convention:

\[
\sigma = \operatorname{Std}(R_t)\sqrt{252}
\]

**Data field clarification:** Although an inline comment in the notebook refers to adjusted closing prices, the implemented code selects the `Close` column, not `Adj Close`.

## Using the Dataset with Google Colab

The final project notebook is designed to run in Google Colab. Its initial cell prompts the user to upload an archive named `Indian_Stocks_Data.zip` and extracts the files into:

```text
/content/indian_stocks/
```

Since the individual CSV files are already included in this repository, you can generate the required ZIP archive locally.

Run the following Python code from the repository root:

```python
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

data_dir = Path("data/Indian_Stocks_Data")

with ZipFile("Indian_Stocks_Data.zip", "w", ZIP_DEFLATED) as archive:
    for csv_file in sorted(data_dir.glob("*.csv")):
        archive.write(csv_file, arcname=csv_file.name)

print("Dataset archive created successfully!")
```

**Important:** The ZIP archive should contain the 12 CSV files directly at its root, without an additional parent directory.

### Execution Steps

1. Open `notebooks/MCS_with_Jiang_Xiao_Validation.ipynb` in Google Colab.
2. Execute the first notebook cell.
3. Upload the generated `Indian_Stocks_Data.zip` file when prompted.
4. Execute the remaining notebook cells in sequence.

## Data Source and Attribution

The capstone report identifies Yahoo Finance, accessed through the `yfinance` library, as the source used for historical stock-price data.

Users should retain appropriate source attribution and review the applicable data-provider terms before reusing or redistributing the dataset.

The inclusion of these files in this repository does not imply unrestricted rights for commercial redistribution or other uses.

---

**Related Resource:** [Project Notebook](../notebooks/MCS_with_Jiang_Xiao_Validation.ipynb)
