# Data

Put your dataset file(s) in this folder, and fill in the details below. They feed your M1 data context statement and your website's credits.

| | |
|---|---|
| **Dataset name** | yfinance |
| **Who collected it, and why** | Yahoo Finance. It was collected for the purposes of  sharing market data & historical prices of public equities.  |
| **Source (link)** | https://pypi.org/project/yfinance/ |
| **Licence** | Apache-2.0 |
| **Date downloaded** | 2026-10-11 |
| **Shape** | (1100 + 7689429, 54 + 6) |

## Files

| File | What it contains |
|---|---|
| `stocks_info.csv` | 54 attributes per stock |
| `stocks_history_max.csv` **(NOT UPLOADED; Size > 50MB)** | 7 attributes per each day and stock (for all available history up to 2026-10-11)|
| `stocks_history_max_wider.csv` **(NOT UPLOADED; Size > 50MB)** | 7 (from `stocks_history_sample.csv`) + 11 (non date-based from `stocks_info.csv`) attributes per each day and stock (for all available history up to 2026-10-11) |
| `stocks_history_sample.csv` | 7 attributes per each day and stock (only for 2026-09-08 to 2026-9-09) |
| `stocks_history_sample_wider.csv` | 7 (from `stocks_history_sample.csv`) + 11 (non date-based from `stocks_info.csv`) attributes per each day and stock (only for 2026-09-08 to 2026-9-09) |
| `chapter4_wrangling.ipynb` | Cleaned prices (dropped splits and days with fewer than 100 stocks), built a market proxy and each stock's actual beta, grouped stocks by listed beta, and summarised by group, week, month and period. |
| `chapter4_data.csv` | Chapter 4 dataset: six small tables stacked in one file, told apart by the `table` column (`stock`, `fan`, `weekly`, `period`, `heat`, `meta`). |
| `chapterX_wrangling.ipynb` | Wrangling to create chapter X dataset. ADD DESCRIPTION (Cleaned Y, filtered Y, reshaping Y, joined Y, etc.) |
| `chapterX_data.csv` | Chapter X specific dataset |
| `long_financial_health.csv` | Chapter 2 Data |

> To get `stocks_history_max.csv` & `stocks_history_max_wider.csv` uncomment the related code in `m1/eda.ipynb`

## Size

- **Under 50 MB:** commit the file to this folder.
- **50 MB or more:** don't commit it. Add the file name to `.gitignore`, and write the exact steps to get it below, so a teammate or TA can reproduce your work.
- **Never use Git LFS.**

[If your data isn't committed: write the download link and steps here.]

## Changes you made to the data

Don't edit the original file. If you clean or reshape the data, do it in a notebook, and list what you changed here (for example, "Dropped 12 rows with impossible negative prices, see `m1/eda.ipynb`").
