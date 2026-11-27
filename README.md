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
6. **Loads the clean table into PostgreSQL** (table `customer`, database `customer_behavior`) using SQLAlchemy. The notebook also includes equivalent connection code for MySQL and SQL Server.

## Project Structure

```
.
├── Customer_Shopping_Behavior_Analysis.ipynb   # Cleaning, feature engineering, DB load
├── customer_shopping_behavior.csv              # Raw dataset
├── .env.example                                # Template for database credentials
├── requirements.txt
└── README.md
```

## How to Run

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Create the database** named `customer_behavior` in PostgreSQL (for example, through pgAdmin).
4. **Set up your credentials.** Copy `.env.example` to `.env` and fill in your own PostgreSQL details. The `.env` file is not tracked by Git.
5. **Run the notebook** top to bottom. The last PostgreSQL cell creates the `customer` table.

## SQL Analysis

> _Add your queries and findings here once they are done._ Example questions to answer:
> - Which product categories generate the most revenue?
> - Do customers who use discounts spend more or less per order?
> - How do review ratings differ by category and season?
> - Do subscribers purchase more often than non-subscribers?
> - Which age groups and locations contribute the most revenue?

## Power BI Dashboard

> _Add dashboard screenshots to a `images/` folder and link them here._

## Key Insights

> _Add 4 to 5 findings from your SQL and dashboard work, each with a number to back it up._

## Future Improvements

- Add exploratory data analysis with charts (seaborn or matplotlib).
- Build a customer segmentation model (for example, K-Means clustering).
- Publish the Power BI dashboard and link it here.

