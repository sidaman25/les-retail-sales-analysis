# LES Retail Sales Analysis

An end-to-end Excel analytics project for **LES Retail**, a supermarket chain — built from a client-style brief, a raw star-schema dataset, and nothing else. Every report, the data model, and the interactive dashboard were designed and built by me.

**Headline numbers (30 Nov – 15 Dec 2020):** ₹129,524 revenue · 50 transactions · 50 customers · 1,855 units sold · 10 cities · 3 categories

---

## The Brief

The chain's new sales acceleration manager asked for an end-to-end analysis covering:

- High-value customers
- Basket size of customers
- Fast-moving products
- Location performance
- Sales by product, category and location
- Key areas to improve

## What I Delivered

| Sheet | Contents |
|---|---|
| **Executive Summary** | Overall performance, key findings, management focus areas and strategic recommendations |
| **Report 1** | Customers with top transactions — highest transaction ₹7,762 |
| **Report 2** | Product sales for 8–15 Dec 2020 (the manager's requested week) — ₹70,383, with a timeline so any period can be inspected |
| **Report 3** | ARPU (Average Revenue Per User) by city and by state — Kanpur tops city ARPU at ₹3,974; Uttar Pradesh tops state ARPU at ₹3,234 |
| **Report 4** | Sales by category with city-level breakup — Cereals lead at ₹49,661 |
| **Dashboard** | 8 KPI cards, 6 charts and a Key Insights strip, all driven by slicers (city, state, category, product, date, period) |

Every report follows an **Insight → Finding → Action** structure, and every figure in the workbook reconciles back to the source total of ₹129,524.

## Key Insights

- Bangalore leads revenue at ₹25,389; Cereals is the top category at ₹49,661
- Pepsi 2L is the fast-moving product by quantity (91 units); Cornflakes_1Kg leads the 8–15 Dec week by revenue (₹5,372)
- Over half of all revenue (₹70,383 of ₹129,524) came in the final 8 days
- Kanpur has the highest city ARPU (₹3,974) — on only 3 users, so the figure is flagged as small-sample in the report
- The top 5 products generated ~36% of the week's revenue

## How It's Built

- **Star schema** — `Sales_fact` (569 line items) with `Category_dim` and `Geography_dim`, loaded into the Excel **Data Model (Power Pivot)** with one-to-many relationships
- **DAX** — an ARPU measure (`DIVIDE` + `DISTINCTCOUNT`) that recalculates live under every slicer
- **15 PivotTables** power the reports and the dashboard; slicers use Report Connections so one selection drives every visual together
- **Combo chart with a secondary axis** — ARPU bars with a Users line, so a high ARPU built on very few users is visible at a glance
- The original source table is kept untouched on its own sheet; all working calculations live separately

## Skills Demonstrated

Data modelling (star schema, keys, filter flow, circular-path resolution) · Power Pivot & DAX measures · PivotTables & Distinct Count · GETPIVOTDATA-driven KPI cards · slicers & timelines · combo charts & secondary axes · KPI design · data reconciliation & error auditing · executive reporting & data storytelling

## Case Study: Why a 569-Row Excel File Took 10 Minutes to Open

**Problem.** The workbook (star schema, Data Model, pivot tables, slicers, interactive dashboard) grew to a ~10-minute open time and intermittent Excel crashes, despite containing only 569 rows of data.

**Cleanup.** Profiled the workbook and removed a hidden scratch sheet containing `#REF!` errors, a duplicate report-compilation sheet, unused pivot tables (20 → 12) and orphaned slicers. Every removal was preceded by a dependency check (which charts, KPI cells and helper ranges each pivot fed) and followed by reconciliation — total sales ₹129,524 and all dashboard KPIs verified unchanged.

**Hypotheses tested and rejected.**
- *Hardware* — other workbooks opened instantly on the same machine; Excel also makes minimal use of the GPU.
- *File size* — the fixed file is slightly larger than the broken one.
- *Duplicated Data Model table* — an AI assistant proposed that the fact table was loaded twice ("Range" / "Range 1") and recommended deleting a model table. Inspecting the model definition showed "Range 1" is the `Category_dim` table (auto-named when added from a range). Deleting it would have broken the Category/Product slicers and dependent charts. The star schema was correct as designed.

**Root cause and fix.** The workbook's internal parts (Data Model metadata, pivot cache definitions, styles) had become layered through weeks of edits across different tools and Excel versions, forcing Excel to untangle them at load. A single native Excel re-save rewrote all parts in Excel's own format. Result: identical content, instant open.

**Takeaway.** Tooling — AI included — proposes; the analyst disposes. Every destructive suggestion was verified against the file's actual structure before being acted on, which is the only reason the dashboard survived its own debugging.

## Files

- `LES_Retail_Sales_Analysis.xlsx` — the complete workbook (source data, data model, reports, dashboard). Open in Microsoft Excel; use the slicers on the Dashboard sheet to explore.

## Author

**Aman Siddiqui** — Data Analyst (transitioning from Sports Physiotherapy)
LinkedIn: https://www.linkedin.com/in/aman-siddiqui-pt

## License

© 2026 Aman Siddiqui. All rights reserved — see `LICENSE`. This project is shared for portfolio and evaluation purposes.
