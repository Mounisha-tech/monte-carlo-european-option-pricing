# Dataset setup

The main stock dataset is not included in this repository.

The final notebook prompts for a ZIP archive named `Indian_Stocks_Data.zip` through Google Colab's file-upload widget. The notebook extracts the archive to `/content/indian_stocks/` and reads CSV files from that directory.

Each CSV is expected to have:
- a two-row column header (`header=[0, 1]`);
- the first column as the date index (`index_col=0`, parsed as dates);
- a `Close` field that can be selected as a two-level column.

The main notebook code selects `df["Close"].iloc[:, 0]`. Although an older inline code comment says “adjusted closing prices,” the actual selected column is `Close`, not `Adj Close`.

Check the original dataset source, licensing, and redistribution terms before committing the archive to a public repository.
