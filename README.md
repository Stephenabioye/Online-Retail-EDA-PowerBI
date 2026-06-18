# Online Retail Store — Exploratory Data Analysis

## Overview
An end-to-end data cleaning and exploratory analysis project built in **Power BI**, using a real-world transactional dataset from a UK-based online retail store. The dataset contains **541,909 rows** of sales transactions recorded between **December 2010 and December 2011**, covering products, customers, and orders across multiple countries.

## Tools Used
- Microsoft Power BI (data cleaning, Power Query, dashboard design)
- Power Query (data transformation and feature engineering)

## Dataset
| Field | Details |
|---|---|
| Rows | 541,909 transactions |
| Period | December 2010 – December 2011 |
| Columns | InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country |
| Source | Online retail transactional data |

## Data Cleaning Steps
- Removed **9,288 cancelled orders** (InvoiceNo starting with "C")
- Filtered out negative and zero values in `Quantity` and `UnitPrice`
- Replaced 1,454 missing `Description` values with "Unknown"
- Replaced 135,080 missing `CustomerID` values with "Guest"
- Created a `Revenue` column: `Quantity × UnitPrice`
- Extracted `Year`, `Month Name`, `Month Number`, and `Day of Week` from `InvoiceDate`
- Final clean dataset: **530,104 rows**

## Key Metrics
| Metric | Value |
|---|---|
| Total Revenue | $9.75M |
| Total Orders | 19,960 |
| Total Customers | 4,372 |
| Total Products | 3,828 |
| Avg Order Value | $488 |


## Key Insights

### 1. UK Dominates Revenue
The United Kingdom accounts for **$8.19M — 89.4% of total revenue**. The next largest market, Netherlands, contributes only $284.6K. The business is heavily concentrated in a single market, creating significant revenue risk.

### 2. Strong Christmas Seasonality
Revenue peaks sharply in **November ($1.46M)** and **December ($1.18M)**, driven by Christmas gift shopping. February ($498.K) and April ($493.2K) are the weakest months, revealing significant seasonal swings that require proactive inventory and cash flow planning.

### 3. High Volume of Guest Purchases
Over **132,220 transactions** were made by unregistered customers with no CustomerID. These buyers cannot be retargeted, analysed for loyalty, or included in customer retention strategies — representing a major missed opportunity.

### 4. Thursday and Tuesday are Peak Trading Days
Thursday generates the highest revenue at **$2.11M**, followed closely by Tuesday at **$1.96M**. Sunday is the weakest trading day at **$805K**, and Saturday records no transactions at all.

### 5. Top Products Drive Disproportionate Revenue
Gift and homeware items consistently lead sales. The **REGENCY CAKESTAND 3 TIER** ($164.7K) is the top revenue-generating product, confirming the store's positioning as a gift and home décor retailer.

### 6. Cancellation Rate Warrants Monitoring
9,288 cancellations represent approximately **1.7% of all transactions**. While not critical, investigating the reasons behind cancellations could help recover lost revenue and improve customer satisfaction.

## Business Recommendations

1. **Reduce UK market dependency** — diversify revenue across Germany, France, and the Netherlands which already show existing demand, to reduce single-market risk.

2. **Capitalise on the November–December peak** — build inventory and launch marketing campaigns from September to capture early Christmas shoppers before the peak rush.

3. **Convert guest buyers to registered accounts** — introduce checkout incentives (discounts, loyalty points) to encourage account registration and enable retargeting and customer lifetime value tracking.

4. **Investigate cancellations** — analyse cancelled orders by product, country, and time to identify root causes such as stock issues, delivery failures, or pricing errors.

5. **Explore weekend trading opportunities** — Saturday shows zero activity and Sunday is the weakest day. A targeted weekend promotion strategy could unlock meaningful additional revenue.

6. **Protect top-performing products** — ensure consistent stock availability and prominent visibility for REGENCY CAKESTAND and WHITE HANGING HEART T-LIGHT HOLDER, which are proven revenue drivers.

## Dashboard Visuals
- KPI Cards — Total Revenue, Orders, Customers, Products, Avg Order Value
- Line Chart — Monthly Revenue Trend (Dec 2010 – Dec 2011)
- Bar Chart — Top 10 Countries by Revenue
- Bar Chart — Top 10 Products by Revenue
- Bar Chart — Top 10 Products by Quantity Sold
- Column Chart — Revenue by Day of Week
- Donut Chart — UK vs Rest of World Revenue Split

## Project Files
| File | Description |
|---|---|
| `OnlineRetail.xlsx` | Raw dataset |
| `OnlineRetail_Dashboard.pbix` | Power BI dashboard file |

## About
This project was completed as part of a **Data Analytics Internship at AnalystLab Africa (2026)**, demonstrating skills in large-scale data cleaning, Power Query transformation, exploratory data analysis, and business intelligence dashboard design.

**Portfolio:** [github.com/Stephenabioye](https://github.com/Stephenabioye)
