# DAX measures

[Back to project overview](../README.md)

| Measure | Calculated DAX | Meaning |
| --- | --- | --- |
| Total Sales | `SUM('Sales'[Total Sales Amount])` | Sales value in the current filter context |
| Total Quantity Sold | `SUM('Sales'[Quantity])` | Units sold |
| Total Customers | `DISTINCTCOUNT('Sales'[Customer ID])` | Distinct customers with sales records |
| Total Orders | `DISTINCTCOUNT('Sales'[Order ID])` | Distinct orders, used as the denominator for both averages |
| Average Order Value | `DIVIDE([Total Sales],[Total Order])` | Sales per order |
| Average Order Quantity | `DIVIDE([Total Quantity Sold], [Total Orders])` | Units per order |

`DIVIDE` returns blank when the order count is zero or blank. Year and supplier slicers filter the sales rows used by the measures.

