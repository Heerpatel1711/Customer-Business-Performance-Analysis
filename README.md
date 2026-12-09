# Customer & Business Performance Analysis (SQL)

A MySQL project that analyses sales data to understand customer behaviour and business performance by category, region, segment and product.

## Business Questions
- How much revenue and profit does the business make?
- Which categories, regions, segments and products perform best?
- Who are the top customers, and how often do they buy?
- How do sales change month by month?

## Tools Used
- MySQL 8 and MySQL Workbench
- SQL: aggregation, GROUP BY, ORDER BY, DISTINCT, date functions

## Dataset
Sample sales dataset with 1,000 orders from 2025. It covers 4 regions, 3 categories, 3 customer segments and 15 products.

Columns: OrderID, OrderDate, CustomerID, CustomerName, Segment, Region, Category, Product, Sales, Quantity, Discount, Profit

## Queries in `sql/Customer_Business_Analysis.sql`
1. Total revenue and profit
2. Category-wise performance
3. Top 10 customers by revenue
4. Regional performance
5. Monthly sales trend
6. Segment-wise performance
7. Product profitability
8. Customer purchase frequency

## Validation
Query 1 returns Total Revenue = 767,577 and Total Profit = 228,608.62. These match the KPI cards in my Power BI project, [Sales & Profitability Intelligence Dashboard](../01_Sales_Profitability), so SQL and Power BI agree on the same data.

## How to Run
1. Open MySQL Workbench and run `CREATE DATABASE customer_analysis;` then `USE customer_analysis;`
2. Right-click **Tables**, choose **Table Data Import Wizard**, and import the CSV from the `data` folder as a table named `sales_data`.
3. Open `sql/Customer_Business_Analysis.sql` and run it.

## Author
Heer Patel, B.Tech Information Technology
