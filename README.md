# Supply Chain Performance Dashboard (Power BI)

More than half of all orders at DataCo arrive late. I built a 3-page Power BI dashboard on 1.8 lakh order records to find out where sales come from, why deliveries are late, and where the company loses money.

## Dataset
- [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) on Kaggle
- 180,519 order items (65,752 orders), 2015 to January 2018, across 5 markets and 23 regions

## Dashboard pages

### 1. Overview
![Overview](overview.png)

### 2. Delivery Performance
![Delivery](delivery.png)

### 3. Profit & Risk
![Profit and Risk](profit_risk.png)

## What I did
1. **Power Query:** removed personal data (customer emails, passwords, names) and duplicate columns, fixed US-format dates using the English (United States) locale, and created a Delay Days column (actual minus scheduled shipping days).
2. **Data model:** built a star schema with one fact table (FactOrders) and three dimension tables (DimCustomer, DimProduct, DimDate), with one-to-many relationships. DimDate is created with DAX and marked as a date table.
3. **DAX:** 15 measures, including Total Orders (DISTINCTCOUNT, because each row is an order item), Late Delivery % (CALCULATE + DIVIDE), Loss Amount, and Sales YoY % (SAMEPERIODLASTYEAR).
4. **Design:** KPI cards, synced slicers (Year, Market, Customer Segment) across all pages, Top N filters and conditional formatting.

## Key insights
- **54.8% of orders were late.** Only 17.8% arrived on time and 23.0% arrived early.
- **The problem is the promise, not the speed.** First Class orders are promised in 1 day but take 2, so 95.3% are late. Second Class is promised in 2 days but takes about 4 (76.7% late). Standard Class arrives on time on average (38.1% late).
- **Late delivery is not a regional problem.** Every region is between 49.5% (Canada) and 57.6% (Central Africa), so the cause is in shipping modes and scheduling, not location.
- **Loss-making orders cost $3.9M**, almost as much as the total profit of $4M.
- **Europe ($9.8M) and LATAM ($9.2M)** bring in more than half of all sales, and the Fan Shop department alone brings in $15.4M.
- **1,488 orders are marked as suspected fraud.**

## Recommendations
- Make delivery promises for First and Second Class realistic, or speed up those shipments first.
- Review loss-making orders and low-margin categories like Strength Training (0.7% margin).
- Check suspected fraud orders before shipping.

## Note on the data
Sales are stable at about $0.9–1.0M a month until September 2017. The drop after that comes from fewer records in the dataset, so it is shown as a data gap, not a real fall in sales.

## Tools
Power BI Desktop, Power Query, DAX

## Files
- `DataCo_Supply_Chain.pbix`: the Power BI file
- `DataCo_Dashboard.pdf`: all 3 pages as a PDF
- `overview.png`, `delivery.png`, `profit_risk.png`: page screenshots





