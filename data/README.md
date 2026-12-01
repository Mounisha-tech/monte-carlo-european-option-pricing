# Dataset

The repository includes the historical stock-price CSV files used in the main 12-stock Monte Carlo option-pricing experiment.

## Included files

The dataset is stored in `data/Indian_Stocks_Data/` and contains 12 CSV files:

| File | Company |
|---|---|
| `TCS.csv` | Tata Consultancy Services |
| `Infosys.csv` | Infosys |
| `Wipro.csv` | Wipro |
| `HCL_Tech.csv` | HCL Technologies |
| `HDFC_Bank.csv` | HDFC Bank |
| `ICICI_Bank.csv` | ICICI Bank |
| `SBI.csv` | State Bank of India |
| `Reliance.csv` | Reliance Industries |
| `ONGC.csv` | Oil and Natural Gas Corporation |
| `NTPC.csv` | NTPC |
| `HUL.csv` | Hindustan Unilever |
| `ITC.csv` | ITC |

The capstone report describes the main dataset as approximately two years of historical daily prices, with 494 trading-day observations per stock. It identifies the stocks using their NSE tickers and describes `yfinance` as the data-acquisition tool.

## Data format

The CSV files use a two-row column header. The first column contains the date index. In the main pricing workflow, the notebook reads the `Close` field using:

```python
df = pd.read_csv(
    file,
    header=[0, 1],
    index_col=0,
    parse_dates=True
)

close = df["Close"].iloc[:, 0]
```

**Note:** The code selects `Close`, not `Adj Close`. An inline comment in the notebook refers to adjusted closing prices, but the implemented selection is the `Close` column.

## Running the final notebook in Google Colab

The dataset files are already stored in this repository, under `data/Indian_Stocks_Data/`. The current notebook's first cell, however, prompts for a ZIP file named `Indian_Stocks_Data.zip` and extracts its contents directly into `/content/indian_stocks/`.

To prepare the ZIP expected by the notebook, place the 12 CSV files directly at the root of the archive (do not include an extra parent folder). For example, from the repository root, run:

```python
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

data_dir = Path("data/Indian_Stocks_Data")

with ZipFile("Indian_Stocks_Data.zip", "w", ZIP_DEFLATED) as archive:
    for csv_file in sorted(data_dir.glob("*.csv")):
        archive.write(csv_file, arcname=csv_file.name)
```

Then open `notebooks/MCS_with_Jiang_Xiao_Validation.ipynb` in Google Colab, run the first cell, and upload the generated `Indian_Stocks_Data.zip`. Continue running the notebook cells in order.

## Data usage and attribution

The project report describes the historical data as sourced using Yahoo Finance/`yfinance` for the listed NSE equities. Please retain appropriate source attribution and check the applicable Yahoo Finance data terms before reusing or redistributing the data. The presence of the CSV files in this repository does not imply that the data is licensed for unrestricted commercial use.
