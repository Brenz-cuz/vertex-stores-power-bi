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

## How I built it

I cleaned the retail transactions in Power Query, built a star schema, and used DAX to calculate the sales and order KPIs. Year and supplier slicers let users compare results across the same set of measures.

[Methodology](docs/methodology.md) · [DAX measures](docs/dax-measures.md)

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
