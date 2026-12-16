# Task 03 – Executive Dashboard (Power BI Internship, Swynex)

**Author:** Sharika Anjum F
**Project:** Management reporting (simulated)
**Date:** 16 December 2026

> All data in this repository is synthetic or supplied practice data. No real customer, student or company records are used.

## 1. Purpose

Build a one-page executive dashboard on the star schema from Task 2, with a monthly trend, a regional comparison and a date slicer, and prove it with documented validation tests.

## 2. Tools

- Power BI Desktop, version 2.160.1233.0 (64-bit, November 2026): Report view, Model view, DAX
- Microsoft Excel (validation sheet)

## 3. Inputs

| File | Description |
|---|---|
| `practice-data.csv` | Supplied practice input, 160 rows, 7 fields: sale_id, date, region, product, units, price, cost (identical to the Task 1 and Task 2 input) |
| `data-dictionary.csv` | Supplied field descriptions |
| `validation-template.csv` | Supplied validation template |

The starting point is `StarSchema.pbix` from Task 2, saved as a new file `ExecutiveDashboard.pbix`.

## 4. Original-to-output workflow

```
practice-data.csv
   -> Task 1: cleaning in Power Query (Clean_Sales)
   -> Task 2: star schema (FactSales, DimProduct, DimDate) and DAX measures
   -> Task 3: report page "Executive Dashboard"
        KPI cards  -> trend chart  -> regional chart  -> date slicer
   -> Validation tests and screenshots
```

No new data transformations or measures were needed for this task; the dashboard uses the Task 2 model and measures.

## 5. Dashboard contents

![Dashboard] <img width="1906" height="1111" alt="05_t04_reconciliation" src="https://github.com/user-attachments/assets/e3dece1e-3e84-43da-93fb-8626b56cd44e" />


| Element | Type | Fields | Purpose |
|---|---|---|---|
| Total Sales, Profit, Profit Margin %, Total Units | Cards | Measures from Task 2 | Headline KPIs |
| Monthly Sales Trend | Line chart | `DimDate[Month Name]`, Total Sales | **Trend** over January to May 2026 |
| Sales and Profit by Region | Clustered bar chart | `FactSales[region]`, Total Sales, Profit | **Regional comparison**, sorted by sales |
| Select date range | Slicer (Between) | `DimDate[Date]` | **Date slicer**; filters every visual |
| Title band and footer | Shape and text | none | Context and a "synthetic data" label |

`DimDate[Month Name]` is sorted by `Month Number`, so months appear in calendar order. The regional chart uses `FactSales[region]` directly, because region was kept in the fact table in Task 2.

### Measures used (defined in Task 2)

```
Total Units     = SUM ( FactSales[units] )
Total Sales     = SUMX ( FactSales, FactSales[units] * FactSales[price] )
Total Cost      = SUMX ( FactSales, FactSales[units] * FactSales[cost] )
Profit          = [Total Sales] - [Total Cost]
Profit Margin % = DIVIDE ( [Profit], [Total Sales] )
```

### Layout (page size 1280 x 720)

| Element | X | Y | Width | Height |
|---|---|---|---|---|
| Header band | 0 | 0 | 1280 | 80 |
| Cards (4) | 30, 340, 650, 960 | 100 | 290 | 100 |
| Date slicer | 30 | 220 | 1220 | 70 |
| Trend chart | 30 | 310 | 600 | 380 |
| Regional chart | 650 | 310 | 600 | 380 |
| Footer text | 30 | 695 | 1220 | 20 |

### Design

One font (Segoe UI) and a small palette: navy `#102040`, blue `#2563EB`, light blue `#93B4FF`, page background `#F4F7FC`, white cards. Gaps between visuals are 20 and the side margins are 30.

## 6. Key observations (from the data)

- East is the largest region: 3,21,048 of the 9,33,826 total sales (about 34%).
- February is the lowest month (1,75,469); January is the highest (2,10,584).
- Profit margin is about 90% overall; see the limitations.

## 7. Assumptions

- `price` and `cost` are per unit and in the same currency.
- Sales = units x price; Cost = units x cost; Profit = Sales - Cost.
- The date range of the dashboard is 1 January to 31 May 2026, the range of `DimDate`; the data itself ends on 30 May 2026.
- Numbers on screen use Indian digit grouping (for example 9,33,826 = 933,826).

## 8. Decisions

- One page only, so an executive can read it at a glance.
- A "Between" date slicer on `DimDate[Date]`, so all visuals respond to one control.
- Exact numbers on cards (display units set to None) instead of shortened values such as 934K.
- The regional chart is sorted by sales, descending.
- The Task 2 test measures are hidden from the report view.

## 9. Validation summary

Expected values were calculated from the CSV outside Power BI before testing. Details are in `task3-validation-completed.xlsx`; screenshots are in `03_evidence/`.

| Test | Case | Expected | Result | Evidence |
|---|---|---|---|---|
| T01 | Normal input, full range (01-01 to 31-05) | Cards 9,33,826 / 8,39,710 / 89.92% / 3,349; months Jan 2,10,584, Feb 1,75,469, Mar 1,83,655, Apr 1,80,211, May 1,83,907; regions East 3,21,048, West 2,35,729, South 1,98,914, North 1,78,135 | Pass: cards, trend labels and regional labels matched to the nearest thousand | `01_dashboard_full_range.png` |
| T02 | Date slicer 01-02-2026 to 31-03-2026 | Cards 3,59,124 / 3,23,707 / 90.14% / 1,259; trend shows only February and March; regions East 1,46,205, North 80,288, South 70,749, West 61,882 | Pass: cards, trend and regional values matched | `02_slicer_feb_mar.png` |
| T03 | Empty case: slicer set to 31-05-2026 only (no sales on that day) | Cards blank, no error | [fill after running] | `06_t03_empty_slicer_day.png` |
| T04 | Reconciliation: regional values and monthly values add up to the total | Both sums equal 9,33,826 | Pass: regional sales labels and monthly labels each sum to 934K, equal to the total to the nearest thousand | `05_t04_reconciliation.png` |

## 10. How to reproduce

1. Open `02_working/ExecutiveDashboard.pbix` in Power BI Desktop.
2. Click **Home > Transform data**. If a `DataSource.NotFound` error appears, open the gear icon next to **Source** for `Clean_Sales` and browse to `practice-data.csv` in `01_original/`.
3. Click **Close & Apply** and open the **Executive Dashboard** page.
4. Set the slicer as described in section 9 and compare the visuals with the expected values.

## 11. Limitations

- The data is synthetic and small (160 rows, 5 products, 4 regions, 5 months).
- Cost values are far below prices, so the profit margin (about 90%) is unrealistic; this is a property of the practice data.
- The dashboard is a single static page; it was not published to the Power BI service and has no drill-through or bookmarks.
- Region is not a separate dimension, so the regional chart reads it from the fact table.
- Time-intelligence measures (year to date, month over month) were outside the task and are not included.
- File paths in Power Query are absolute; if the folder moves, update the Source step.

## 12. Repository structure

```
01_original/    practice-data.csv, data-dictionary.csv, validation-template.csv
02_working/     ExecutiveDashboard.pbix
03_evidence/    screenshots, task3-validation-completed.xlsx
README.md
```
