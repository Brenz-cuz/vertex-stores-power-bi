# Methodology

[Back to project overview](../README.md)

1. **Prepare the sales data.** In Power Query, check for duplicate rows and missing identifiers. Standardise category and location labels, set order dates to Date, and validate quantities, prices and sales amounts.
2. **Build the model.** Use the sales fact table for transaction activity and connect it to Customer, Product, Store, Supplier and Date dimensions through one-to-many relationships. Use the Date dimension for monthly trends and year comparisons.
3. **Calculate and review the KPIs.** Sum sales and quantities. Count distinct customers and orders so repeated order lines contribute to totals without inflating the customer or order count. Calculate order averages from these totals and compare results by year and supplier.

[View DAX measures](dax-measures.md).
