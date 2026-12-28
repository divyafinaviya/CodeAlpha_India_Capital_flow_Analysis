# India's Business Investment Analysis (CodeAlpha Task 2)

An exploratory data analysis (EDA) notebook in Python/Google Colab examining Indian state-level investment shifts, sector-level revenue vs. capital assets, macro-category rollups, and top-3 company revenue concentration across sectors.

## Datasets Expected

Place the following Excel files in the working directory (or update the paths in the notebook):

* `india_state_investment_2yr.xlsx` — 7 rows, 4 columns; state-level YoY investment comparison (`State`, `Prev_Period_Investment_USD_M`, `Curr_Period_Investment_USD_M`, `YoY_Growth_Percent`).
* `india_sector_investment_2yr.xlsx` — 27 rows, 6 columns; sector revenue and capital assets (`Sector`, `Macro_Category`, `Leading_Companies_Count`, `Sector_Revenue_USD_B`, `Sector_Capital_Assets_USD_B`, `Capital_to_Revenue_Diff_Pct`).
* `india_sector_top3_companies.xlsx` — 49 rows, 6 columns; top 3 companies per sector (`Sector`, `Macro_Category`, `Sector_Rank`, `Company_Name`, `Revenue_USD_Billions`, `Assets_USD_Billions`).

## What the Notebook Does

1. **Data Loading & Inspection**: Loads all three Excel files with `pandas`, configures `seaborn` (`whitegrid`, `viridis`), and prints shapes, `info()`, and sample rows.
2. **Data Quality & Consistency Checks**:
   - Verifies **0 nulls** and **0 duplicate rows** across all three datasets.
   - Strips whitespace on `Sector` in `df_sector` and `df_top3` and confirms no sector mismatches (`set()`).
   - Recomputes YoY growth from `Prev_Period_Investment_USD_M` and `Curr_Period_Investment_USD_M` and confirms no discrepancy against `YoY_Growth_Percent`.
3. **Summary & Macro Aggregations**:
   - Computes descriptive statistics (`describe().round(2)`) for each dataset.
   - Aggregates `df_sector` by `Macro_Category` (sector count, company count, total revenue, total assets), sorted by total assets.
4. **Concentration Analysis**:
   - Aggregates `df_top3` by `Sector`, merges with `df_sector`, and computes `Top3_Rev_Share_Pct` and `Top3_Asset_Share_Pct`.
   - Displays the top 10 sectors by revenue along with their Rank 1 company.
5. **2x2 EDA Dashboard**: Generates and saves `CodeAlpha_Task2_EDA_Summary.png` (300 DPI) containing:
   - Previous vs. current period state investment (USD M).
   - Top 10 sectors: revenue vs. capital assets (log scale, USD B).
   - Top-3 companies' revenue share (%) in the top 10 sectors.
   - Top 10 individual companies by revenue (USD B).

## Snapshot of Outputs in Notebook

- **Macro categories (by total assets)**: *Services, Banking & Retail* leads with **$4,223.2B** in assets and **$537.4B** in revenue across 5 sectors (28 companies), followed by *Manufacturing, Metals & Pharma* ($287.0B assets) and *Technology & Telecom* ($262.9B assets).
- **Top revenue sectors & concentration**: *Banking* ($281.3B, 53.18% top-3 share, led by State Bank of India) and *Oil and gas* ($241.5B, 93.33% top-3 share, led by Indian Oil Corporation) top the list, with several sectors showing 100% top-3 revenue concentration in the merged view.

## Setup & Usage

```bash
pip install pandas numpy matplotlib seaborn openpyxl