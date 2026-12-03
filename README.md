# Customer Shopping Behavior Analysis

A data analytics project that cleans and prepares a retail customer shopping dataset in **Python (pandas)**, loads it into a **PostgreSQL** database, and sets it up for SQL analysis and Power BI dashboarding.

---

## Problem Statement

A retail company wants to understand how its customers shop so it can improve sales, engagement, and marketing. This project looks at customer behavior across factors such as discounts, review ratings, seasons, payment methods, shipping types, and subscription status.

## Dataset

- **File:** `customer_shopping_behavior.csv`
- **Size:** 3,900 rows and 18 columns
- **Key columns:** Customer ID, Age, Gender, Item Purchased, Category, Purchase Amount (USD), Location, Size, Color, Season, Review Rating, Subscription Status, Shipping Type, Discount Applied, Promo Code Used, Previous Purchases, Payment Method, Frequency of Purchases

## Tools and Technologies

| Purpose | Tool |
|---|---|
| Data cleaning and feature engineering | Python, pandas |
| Database | PostgreSQL (pgAdmin) |
| Python to database connection | SQLAlchemy, psycopg2 |
| Notebook environment | Jupyter Notebook |
| Dashboard | Power BI |

## What the Notebook Does

1. **Loads the data** with pandas and inspects it using `head()`, `info()`, and `describe()`.
2. **Handles missing values.** `Review Rating` had 37 missing values. These were filled with the **median rating of each product category**, so a clothing item and an accessory are not filled with the same number.
3. **Standardizes column names** to snake_case (for example, `Purchase Amount (USD)` became `purchase_amount`) so they are easy to use in SQL.
4. **Creates new features:**
   - `age_group`: customers split into four groups (Young Adult, Adult, Middle-aged, Senior) using quartile-based binning (`pd.qcut`).
   - `purchase_frequency_days`: the text values in `Frequency of Purchases` (Weekly, Fortnightly, Monthly, Quarterly, and so on) converted into a number of days.
5. **Removes a redundant column.** `Promo Code Used` was identical to `Discount Applied` in every row, so it was dropped.
6. **Loads the clean table into PostgreSQL** (table `customer`, database `customer_behavior`) using SQLAlchemy.

## Project Structure

```
.
├── Customer_Shopping_Behavior_Analysis.ipynb   # Cleaning, feature engineering, DB load
├── customer_shopping_behavior.csv              # Raw dataset
├── .env.example                                # Template for database credentials
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/korsalasya/customer-behaviour-analysis.git
   cd customer-behaviour-analysis
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Create the database** named `customer_behavior` in PostgreSQL (for example, through pgAdmin).
4. **Set up your credentials.** Copy `.env.example` to `.env` and fill in your own PostgreSQL details. The `.env` file is not tracked by Git.
5. **Run the notebook** top to bottom. The last cell creates the `customer` table in PostgreSQL.

## SQL Analysis

_SQL queries and findings will be added here._ Questions this project aims to answer:

- Which product categories generate the most revenue?
 SELECT category,
       COUNT(*) AS total_orders,
       SUM(purchase_amount) AS total_revenue,
       ROUND(100.0 * SUM(purchase_amount) / SUM(SUM(purchase_amount)) OVER (), 1) AS revenue_share_pct
FROM customer
GROUP BY category
ORDER BY total_revenue DESC;


- Do customers who use discounts spend more or less per order
  SELECT discount_applied,
       COUNT(*) AS total_orders,
       ROUND(AVG(purchase_amount), 2) AS avg_order_value,
       SUM(purchase_amount) AS total_revenue
FROM customer
GROUP BY discount_applied
ORDER BY avg_order_value DESC;
- How do review ratings differ by category and season
  SELECT category,
       season,
       ROUND(AVG(review_rating)::numeric, 2) AS avg_rating,
       COUNT(*) AS total_reviews
FROM customer
GROUP BY category, season
ORDER BY category, avg_rating DESC;


- Do subscribers purchase more often than non-subscribers
  SELECT subscription_status,
       COUNT(*) AS customers,
       ROUND(AVG(purchase_frequency_days)::numeric, 1) AS avg_days_between_purchases,
       ROUND(AVG(previous_purchases)::numeric, 1) AS avg_previous_purchases,
       ROUND(AVG(purchase_amount)::numeric, 2) AS avg_order_value
FROM customer
GROUP BY subscription_status;


- Which age groups and locations contribute the most revenue
- 
- Revenue by age group:
- SELECT age_group,
       COUNT(*) AS total_orders,
       SUM(purchase_amount) AS total_revenue,
       ROUND((100.0 * SUM(purchase_amount) / SUM(SUM(purchase_amount)) OVER ())::numeric, 1) AS revenue_share_pct
FROM customer
GROUP BY age_group
ORDER BY total_revenue DESC;

Top 10 locations:
SELECT location,
       COUNT(*) AS total_orders,
       SUM(purchase_amount) AS total_revenue
FROM customer
GROUP BY location
ORDER BY total_revenue DESC
LIMIT 10;
## Power BI Dashboard

_Dashboard screenshots will be added here._



## Key Insights

- **Top category:** CATEGORY NAME generated the highest revenue, about X% of total sales.
- **Discounts:** Orders with a discount averaged $X compared with $Y without, so discounts DO / DO NOT raise the order value.
- **Ratings:** The highest average rating was in CATEGORY during SEASON (X.XX), and the lowest was in CATEGORY during SEASON (X.XX).
- **Subscribers:** Subscribers buy every X days on average compared with Y days for non-subscribers.
- **Customers:** AGE GROUP contributes the most revenue (X%), and LOCATION is the top-earning location.

