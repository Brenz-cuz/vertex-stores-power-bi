# Vertex Stores International | Power BI Sales Dashboard

I turned a flat retail sales file into an interactive executive dashboard for comparing 2020 and 2021 performance across products, customers, store locations and suppliers.

![Vertex Stores International executive sales dashboard](vertex-sales-dashboard.webp)

## Executive summary

| KPI | Dashboard result |
| --- | ---: |
| Total sales | $22.72M |
| Units sold | 91K |
| Customers | ~1,000 |
| Average order value | $2,520 |
| Average order quantity | 10.10 units |

## What I built

- **Power Query** — Checked for duplicate transactions, missing values and inconsistent identifiers. Standardised text fields, corrected data types and validated dates, prices, quantities and sales amounts.
- **Data model** — Separated the flat file into a sales fact table and Customer, Product, Store, Supplier and Date dimensions. Used one-to-many relationships and a dedicated date dimension for monthly comparisons.
- **DAX** — Created measures for sales, units sold, customers, orders, average order value and average order quantity.
- **Power BI report** — Built five KPI cards with monthly sparklines, year and supplier slicers, and visuals for sales trends, products, categories, locations, customer gender and store managers.

## Findings and business recommendations

| Finding | What to do with it |
| --- | --- |
| Florida led store locations with $6.3M in sales, compared with $3.2M in Illinois. | Compare store counts, footfall and sales per store before using Florida as a benchmark. |
| Clothing led at $5.2M, followed by groceries at $4.8M. P1035 was the highest-selling product code at approximately $180K. | Monitor stock availability and margins for leading products before changing stock allocations. |
| Monthly sales fluctuated in both years. | Compare low and high months with promotion dates and stock availability before planning campaigns. |
| Sales by customer gender ranged from $7.44M to $7.82M. | Use purchase history and category preferences to design more targeted campaigns. |
| Manager 33 led the managers shown at approximately $290K. | Compare manager results with store size, traffic and staffing before drawing conclusions about individual performance. |

Figures are rounded. The recommendations are proposals based on the dashboard.

## Repository contents

This case study includes the dashboard screenshot and project summary. The Power BI report file and source dataset are outside the scope of this repository.


## Methodology

1. **Prepare the sales data.** In Power Query, check for duplicate rows and missing identifiers. Standardise category and location labels, set order dates to Date, and validate quantities, prices and sales amounts.
2. **Build the model.** Use the sales fact table for transaction activity and connect it to Customer, Product, Store, Supplier and Date dimensions through one-to-many relationships. Use the Date dimension for monthly trends and year comparisons.
3. **Calculate and review the KPIs.** Sum sales and quantities. Count distinct customers and orders so repeated order lines contribute to totals without inflating the customer or order count. Calculate order averages from these totals and compare results by year and supplier.

## Calculated measures (DAX)

These example definitions reproduce the KPI logic using illustrative table and column names. The original Power BI model and DAX expressions were unavailable for verification. The examples assume populated customer and order IDs and a sales amount recorded at the row level.

| Measure | Example DAX | Meaning |
| --- | --- | --- |
| Total Sales | `SUM('Sales'[Total Sales Amount])` | Sales value in the current filter context |
| Total Quantity Sold | `SUM('Sales'[Quantity])` | Units sold |
| Total Customers | `DISTINCTCOUNT('Sales'[Customer ID])` | Distinct customers with sales records |
| Total Orders | `DISTINCTCOUNT('Sales'[Order ID])` | Distinct orders, used as the denominator for both averages |
| Average Order Value | `DIVIDE([Total Sales], [Total Orders])` | Sales per order |
| Average Order Quantity | `DIVIDE([Total Quantity Sold], [Total Orders])` | Units per order |

`DIVIDE` returns blank when the order count is zero or blank. Year and supplier slicers filter the sales rows used by the measures.
