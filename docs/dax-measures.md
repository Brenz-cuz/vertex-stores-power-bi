# DAX measures

[Back to project overview](../README.md)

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

## Copyable definitions

Add each expression as a separate measure in Power BI.

```dax
Total Sales =
    SUM('Sales'[Total Sales Amount])
```

```dax
Total Quantity Sold =
    SUM('Sales'[Quantity])
```

```dax
Total Customers =
    DISTINCTCOUNT('Sales'[Customer ID])
```

```dax
Total Orders =
    DISTINCTCOUNT('Sales'[Order ID])
```

```dax
Average Order Value =
    DIVIDE([Total Sales], [Total Orders])
```

```dax
Average Order Quantity =
    DIVIDE([Total Quantity Sold], [Total Orders])
```
