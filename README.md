# NHS Staff Earnings Data Warehouse

**Module:** CSI-7-DAT Data Management — LSBU  
**Database:** NHS_Earnings_DW_Test  
**Source Data:** NHS Staff Earnings Estimates, January–June 2015  
**Stack:** SQL Server 2022 · T-SQL · Power BI Desktop · Azure Data Studio

---

## Overview

A prototype data warehouse built on Kimball's Dimensional Modelling methodology. Six monthly NHS staff earnings CSV files are ingested through a multi-stage T-SQL ETL pipeline into a star schema, then analysed through four stored procedures covering ranking, XML output, CUBE aggregations, and time-series analysis with JSON export. Results are visualised in an interactive Power BI dashboard with cross-filter interactions.

---

## Repository Structure

```
├── Notebook-4 v3 clean run.ipynb   # Main notebook — full ETL pipeline + all 4 stored procedures
├── dataset/
│   ├── nhs-staff-earn-jan-15.csv
│   ├── nhs-staff-earn-feb-15.csv
│   ├── nhs-staff-earn-mar-15.csv
│   ├── nhs-staff-earn-apr-15.csv
│   ├── nhs-staff-earn-may-15.csv
│   └── nhs-staff-earn-jun-15.csv
├── task 4 codes/
│   ├── main/                        # Final stored procedure scripts
│   └── results/                     # Stored procedure output screenshots
└── README.md
```

---

## Star Schema

One fact table surrounded by four dimension tables:

| Table | Description |
|---|---|
| `fact_earnings` | 3,108 rows — one per staff group, payment type, and month |
| `dim_date` | Full temporal hierarchy including NHS fiscal year |
| `dim_staff_group` | 32 staff groups across four hierarchy levels with classification flags |
| `dim_payment_type` | 19 payment codes mapped to human-readable names |
| `dim_category` | Source filter and type classification structure |

**Grain:** one row per unique combination of reporting month, staff group, payment type, and data category.

---

## ETL Pipeline

The notebook runs a three-layer pipeline entirely in T-SQL:

| Layer | Table | Purpose |
|---|---|---|
| Raw Staging | `staging_nhs_earnings` | BULK INSERT from CSV — all columns VARCHAR, no transformation |
| Cleansed | `nhs_staff_earn_clean` | Parsed types, split columns, normalised values, sort key derived |
| Star Schema | `dim_*` + `fact_earnings` | FK-linked dimensional model loaded via INNER JOIN to all dims |

**Key data quality issues resolved:**
- Cumulative CSV structure — each file is a snapshot of all prior months, causing 10,878 raw rows to deduplicate down to 3,108 unique records via `SELECT DISTINCT`
- Four mixed `sort_order` formats standardised using `PATINDEX` and `CHARINDEX`
- Twelve staff group misclassifications corrected via priority-ordered `CASE` patches
- Five missing payment codes (PUBGRP 150–190) added via pre-flight check before fact load

---

## Stored Procedures

| Procedure | Task | Key Technique |
|---|---|---|
| `sp_top3_payment_types_by_quarter` | Top 3 payment types by spend per quarter | `RANK() OVER (PARTITION BY quarter)` |
| `sp_top4_expense_areas_xml` | Top 4 staff categories by total expenditure | `FOR XML PATH`, `ROOT`, `ELEMENTS` |
| `sp_earnings_cube` | Parameterised earnings breakdown across all dimension combinations | `GROUP BY CUBE`, `GROUPING_ID()` bitmask |
| `sp_supplier_earnings_analysis` | Monthly earnings trend with quartile ranking and JSON export | Four-CTE architecture, `NTILE`, `PERCENT_RANK`, `LAG`, `FOR JSON PATH` |

---

## Running the Notebook

1. Open `Notebook-4 v3 clean run.ipynb` in **Azure Data Studio** or **VS Code** with the SQL extension
2. Update the connection string in Cell 1 to point to your SQL Server instance
3. Run cells **top to bottom** — each section depends on the previous one
4. Cells marked ⚠️ **Run once only** — re-running will fail or duplicate data
5. Cells marked 💣 **Destructive** — only run to fully reset the database

> Debug and exploratory cells are collapsed by default. They can be expanded if needed but are not required for a clean run.

---

## Dashboard

Built in Power BI Desktop using DirectQuery against `NHS_Earnings_DW_Test`. Four panels in a 2×2 layout:

- **Top-left (4a):** Clustered bar chart — top 3 payment types by quarter
- **Top-right (4b):** Ranked bar chart — top 4 expense areas
- **Bottom-left (4c):** Matrix highlight table — CUBE earnings breakdown
- **Bottom-right (4d):** Line chart — monthly earnings trend by staff division

All four panels are cross-filter linked. Clicking a bar in 4b filters all other visuals to that staff category.

---

## Key Findings

- Basic Pay accounts for the largest share of NHS staff earnings in every category, every month — consistently the top-ranked payment type in both Q1 and Q2 2015
- Medical-Other is the highest-cost staff category at £467,000 — driven by the breadth of the group across multiple junior doctor grades, not individual earnings
- NHS payroll is structurally stable — month-over-month changes are within 1% across all categories, confirmed independently by both the RANK analysis (4a) and the LAG/Trend analysis (4d)
- Allied Health Professions is the only category showing a consistent upward earnings trend across all six months

---

## References

- Kimball, R. and Ross, M. (2013) *The Data Warehouse Toolkit*, 3rd ed. Wiley.
- NHS Digital (2015) *NHS Staff Earnings Estimates*. Available at: https://www.data.gov.uk/dataset/nhs-staff-earnings-estimates
