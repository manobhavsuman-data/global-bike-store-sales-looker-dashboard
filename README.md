# Global Bike Store Sales — Executive Overview

Interactive Google Looker Studio dashboard analyzing global retail bike sales across 2011–2016 (~113K records).

- **Live Dashboard:** [View in Looker Studio](https://datastudio.google.com/reporting/88340a2b-fe68-4702-8d77-bfed668c6084)
- **Tools Used:** MS Excel (cleaning & validation), Google Looker Studio / Data Studio

## Dashboard Preview
![Executive Overview](dashboard-page1-overview.png)

## Key KPIs
- **Revenue:** 85,271,008
- **Profit:** 42,126,410
- **Profit Margin %:** `SUM(Profit) / SUM(Revenue)` (49.40%)
- **Total Orders / Quantity:** 1,345,316

## Key Highlights & Modeling Notes
- Configured `Year`, `Unit_Cost`, and `Unit_Price` default aggregations to `None` to prevent accidental summation.
- Set `Country` to Geographic type for map rendering and used fixed-size list controls for `Year` and `Product Category`.
- Added calculated `Profit Margin %` formatted as a percentage.
