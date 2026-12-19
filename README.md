# Retail-DataAnalysis
Advanced Retail Data Analytics Project using Excel – Sales, Profitability, Customer Insights, Returns Analysis, and Interactive Dashboard.
Retail Sales & Profitability Analysis
Project Overview
This Excel project analyzes a simulated multi-channel retail business. It is designed as a practical portfolio project for exploring sales, profit, customers, products, returns, regional performance, and delivery operations.
Data disclaimer: The workbook's own Read_Me sheet states that all records are realistic simulated practice data, not actual company transactions.

Workbook Contents
Worksheet	Description
Read_Me	Business scenario, data disclaimer, join keys, KPI definitions, and suggested tools
Dashboard	Summary KPI area and product sales section
PivotTable	Aggregated sales, profit, monthly, regional, channel, product, and category summaries
Orders	1,500 order records with dates, customer/product IDs, quantity, channel, payment, shipping, discounts, sales, cost, profit, status, delivery days, and region
Customers	180 customer records with demographics, city/state, signup date, and segment
Products	20 products with category, unit price, and unit cost
Returns	71 return records with return date, reason, and refund amount
Monthly_Targets	Monthly sales targets by region
Data Model and Relationships
- Orders.CustomerID → Customers.CustomerID
- Orders.ProductID → Products.ProductID
- Returns.OrderID → Orders.OrderID
- Monthly_Targets joins to order aggregates by Month and Region
Use one-to-many relationships from Customers and Products into Orders, and from Orders into Returns as appropriate for the analysis.
KPI Definitions
The workbook defines:
- Net Sales (INR) = Gross Sales (INR) − Discount (INR)
- Profit (INR) = Net Sales (INR) − Cost (INR)
The workbook also states that cancelled orders should be excluded from completed-sales KPIs, while returned orders should be reported separately and handled consistently.
Snapshot of Workbook Data
The existing PivotTable summary displays:
- Net sales: ₹20,903,295
- Profit: ₹5,546,035
- Average net sales / AOV shown: ₹13,935.53
- Order count shown: 1,500
- Customer count shown: 180
Order statuses in the Orders sheet:
- Delivered: 1,375
- Returned: 71
- Cancelled: 54
Returns sheet:
- Return records: 71
- Refund amount total: ₹1,162,525
These are workbook snapshot figures, not independently certified business results. Recalculate the KPIs after applying the agreed order-status rules.
Suggested Analysis Questions
1. What are total gross sales, discounts, net sales, cost, and profit?
2. Which months generate the highest and lowest sales and profit?
3. Which products and categories contribute the most revenue and profit?
4. Which sales channel performs best?
5. Which regions meet or miss their monthly sales targets?
6. What are the most common return reasons and the total refund value?
7. What is the average delivery time by shipping type and region?
8. How do customer segments and locations contribute to sales?
9. What share of orders are delivered, returned, or cancelled?
10. How do discounts relate to profitability?
Recommended Tools
- Excel: Tables, PivotTables, SUMIFS, COUNTIFS, XLOOKUP, charts, conditional formatting, and dashboard controls.
- SQL: Joins, aggregations, CTEs, CASE expressions, date functions, and window functions.
- Power BI: Data model, DAX measures, interactive report pages, slicers, and drill-through.
Review Findings and Fixes Recommended
The workbook has a useful multi-table structure and contains the core data needed for an end-to-end retail analytics portfolio project. However, the dashboard and KPI logic need a cleanup before presenting the workbook as a finished deliverable.
1. Dashboard KPI references appear incorrect. The Dashboard KPI cells reference PivotTable!K4:K9, but the labels are in column K and the corresponding calculated values are in column L. Link the dashboard cards to the value cells in column L (after verifying the exact KPI row).
2. Return value calculation appears incomplete. The PivotTable formula for the return-adjusted amount subtracts Returns!E59:E72, which covers only a small portion of the Returns sheet. Use the full refund range (for example, Returns!E2:E72) or a structured-table reference.
3. Completed-sales KPI needs status filtering. The current summary shows 1,500 orders, while the Orders sheet contains 54 cancelled and 71 returned records. Apply a consistent status rule so cancelled orders are excluded and returned orders are shown separately.
4. Product lookup formulas should be corrected. Several VLOOKUP formulas use shifting ranges and approximate match (TRUE). Use a fixed lookup range and exact match, or use XLOOKUP. Example: =XLOOKUP(E24,Products!$A$2:$A$21,Products!$C$2:$C$21,"Not found").
5. Dashboard labels need proofreading. For example, change Revenew to Revenue and use clear KPI names such as Net Sales, Total Profit, Completed Orders, Unique Customers, Average Order Value, and Refund Value.
6. Refresh and validate PivotTables/charts after correcting formulas and KPI definitions. Confirm that charts use the intended source ranges and include all relevant products/categories.
Suggested Project Workflow
1. Review the Read_Me sheet and confirm the business rules.
2. Check data types, blanks, duplicates, and invalid IDs in every source table.
3. Convert each data range into an Excel Table with a clear name.
4. Validate the relationships using the listed join keys.
5. Rebuild PivotTables using the agreed status and return treatment.
6. Fix dashboard formulas and lookup formulas.
7. Add slicers/filters for month, region, category, channel, and order status.
8. Reconcile dashboard totals against independently calculated totals.
9. Recreate the analysis in SQL and Power BI as portfolio extensions.
Important Limitations
- The dataset is simulated and should be described as a practice/portfolio dataset.
- The current dashboard contains formula-reference and lookup issues; do not present its KPI cards as validated until corrected.
- The workbook does not, by itself, document every business rule for how returned orders affect revenue and profit. Define and document that treatment before final reporting.
