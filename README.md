# Business Analytics Using Python

## Project Overview

This project focuses on analyzing business data to identify trends, evaluate performance, understand customer behavior, and generate actionable business insights using Python.

The analysis covers sales revenue, product profitability, customer retention, marketing performance, delivery operations, returns, demand forecasting, and customer lifetime value.

## Project Objectives

- Analyze revenue and sales performance.
- Identify profitable products and categories.
- Evaluate marketing channel effectiveness.
- Understand customer purchasing and retention patterns.
- Analyze returns, cancellations, and delivery performance.
- Examine discount effectiveness and demand trends.
- Detect unusual transactions and data-quality issues.
- Evaluate sales target achievement.
- Identify products frequently purchased together.
- Estimate historical customer value and profitability.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Excel

## Dataset

The project uses a business analytics practice dataset containing multiple interconnected tables:

- Orders
- Customers
- Products
- Returns
- Marketing Spend
- Sales Targets

The dataset includes transaction-level, customer, product, marketing, and operational information.

## Analysis Coverage

The project consists of 14 business analysis questions, covering:

1. Revenue Trend Analysis
2. Product and Category Profitability
3. Marketing Channel Performance
4. Customer Cohort Retention
5. RFM Customer Segmentation
6. Return Analysis
7. Delivery SLA Analysis
8. Discount Effectiveness
9. Cancellation Analysis
10. Demand Forecasting
11. Anomaly Detection and Data Quality
12. Sales Target Attainment
13. Market Basket Analysis
14. Customer Lifetime Value Analysis

## Project Structure

- `Business_Analytics_Project.ipynb` — Main analysis notebook
- `ai_data_analytics_practice_pack.xlsx` — Original dataset
- `reports/` — Excel analysis reports
- `charts/` — Generated visualizations
- `documentation/` — Project documentation

## Key Learning Outcomes

- Data cleaning and transformation using Pandas
- Data aggregation, merging, and feature engineering
- Exploratory data analysis
- Business KPI calculation
- Customer segmentation
- Data visualization
- Forecasting and anomaly detection
- Translating analytical results into business recommendations

## Conclusion

This project demonstrates how Python can be used to analyze business data, identify operational and customer-related patterns, and support data-driven decision-making.

The analysis emphasizes not only technical implementation but also business interpretation and practical recommendations.


## Key Business Findings

| Analysis Area | Key Finding |
|---|---|
| Customer Retention | Identified Champions, Loyal, At Risk, and Other customer segments using RFM analysis. |
| Returns | Fashion had the highest category return rate at 7.09%. |
| Delivery Performance | Overall on-time delivery rate was 45.58%, below the 85% SLA benchmark. |
| Discount Analysis | Higher discounts generally reduced profit margins, while quantity lift varied by category. |
| Cancellation Analysis | Overall cancellation rate was approximately 5.10% at order-line level. |
| Demand Forecasting | Fashion had the highest forecast demand among the five product categories. |
| Anomaly Detection | Identified 172 order lines for analyst review using IQR-based outlier detection. |
| Target Attainment | Actual revenue was substantially below the recorded target; dataset coverage should be validated before drawing firm conclusions. |
| Market Basket Analysis | Identified product pairs with positive associations for potential cross-selling experiments. |
| Customer Value | Top Value customers contributed approximately 50.5% of total customer contribution profit. |

## Important Limitations

- The analysis is based on the supplied practice dataset.
- Observed associations do not establish causation.
- Forecasts are preliminary and depend on historical data.
- Annualized customer value is an estimate based on historical contribution profit, not a predictive CLV model.
- Contribution profit excludes certain operating expenses.
- Some findings require further validation before business decisions are made.

## Project Visualizations

### Q1 — Monthly Revenue by Region
![Monthly Revenue by Region](charts/monthly_revenue_by_region.png)

### Q2 — Top 10 Products
![Top 10 Products](charts/Q02_top_10_Product.png)

### Q3 — ROAS by Marketing Channel
![ROAS by Marketing Channel](charts/Q03_ROAS_by_Channel.png)

### Q4 — Customer Cohort Retention
![Customer Cohort Retention](charts/Q04_Cohort_Retention.png)


