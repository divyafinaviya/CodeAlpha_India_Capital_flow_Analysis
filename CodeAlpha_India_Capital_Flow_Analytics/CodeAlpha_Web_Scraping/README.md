# India Business Investment & FDI Scraper (CodeAlpha Task 1)

## What This Notebook Does

Scrapes Indian corporate and state-level FDI tables from [Wikipedia](https://en.wikipedia.org/wiki/Main_Page) via the MediaWiki API, cleans and maps sectors into macro categories, and saves three CSVs: top-3 companies per sector, sector revenue vs. capital assets, and two-period state FDI inflows.

## Outputs

* `india_sector_top3_companies.csv` — top 3 companies per sector (49 rows in last run; revenue & assets in USD B).
* `india_sector_investment_2yr.csv` — sector revenue, capital assets, company count, and capital-to-revenue % diff (27 rows).
* `india_state_investment_2yr.csv` — state-level FDI inflows across two periods and % growth (7 rows).

## Run

```bash
pip install requests beautifulsoup4 pandas lxml