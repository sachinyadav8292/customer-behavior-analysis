# Customer Behavior Analysis

End-to-end data analysis and interactive Power BI dashboard exploring customer shopping patterns across categories, age groups, shipping preferences, and subscription status.

![Customer Behavior Dashboard](dashboard.png)

## Key Metrics
- **Number of Customers:** 3.9K
- **Average Purchase Amount:** $59.76
- **Average Review Rating:** 3.75
- **Subscription Split:** 27% subscribed vs. 73% non-subscribed

## Dashboard Views
- **KPI Summary Cards:** Total customers, average purchase amount, and average review rating
- **% of Customers by Subscription Status:** Donut breakdown of subscribed vs. non-subscribed shoppers
- **Revenue & Sales by Category:** Comparison across Clothing, Accessories, Footwear, and Outerwear
- **Revenue & Sales by Age Group:** Breakdown across Young Adult, Middle-aged, Adult, and Senior segments
- **Interactive Slicers:** Filter by Subscription Status, Gender, Category, and Shipping Type

## Files Included
- `customer_behavior_analysis.ipynb` — Data cleaning, preparation, and PostgreSQL load in Python (`pandas`, `SQLAlchemy`)
- `customer_queries.sql` — PostgreSQL queries analyzing revenue, sales count, subscriptions, and age groups
- `my_customer_behavior_dashboard.pbix` — Interactive Power BI Desktop report
- `dashboard_preview.pdf` — Static PDF export of the dashboard
- `dashboard.png` — Screenshot preview shown above
