# E-commerce Sales Dashboard (Power BI)

A Power BI dashboard built from an e-commerce dataset with 51,290 order rows from 2011 to 2014.

## Key results
- Total Sales: $12.64M
- Total Profit: $1.47M (about 11.6% margin)
- Sales grew every year from 2011 to 2014
- Tables is the only sub-category that loses money
- Discounts over 20% lose money

## Pages
- **Overview:** KPI cards, sales trend, profit by sub-category, sales map, and filters
- **Products & Discounts:** profit by sub-category and profit by discount band
- **Returns & Shipping:** return rate by category and sales by ship mode

## What I built
- **Power Query:** cleaned the data, removed unused columns, and created Returns, Product, and Customer tables
- **Data model:** a star schema with a Calendar table and one-to-many relationships
- **DAX measures:** Total Sales, Total Profit, Total Orders, Profit Margin, Return Rate, and Sales YoY

## Files
- `ecommerce-sales-dashboard.pbix`: the Power BI file
- `01-overview.png`, `02-products-discounts.png`, `03-returns-shipping.png`: screenshots of each page
- `ECOMM DATA.xlsx`: the source data
