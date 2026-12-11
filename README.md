# 🛍️ Customer Shopping Behavior Analysis

End-to-end analysis of 3,900 retail transactions using **Python, PostgreSQL and Power BI** to understand spending patterns, customer segments, product performance and subscription behavior, and to turn those findings into business recommendations.

![Python](https://img.shields.io/badge/Python-pandas-blue)
![PostgreSQL](https://img.shields.io/badge/SQL-PostgreSQL-336791)
![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-F2C811)

---

## 📌 Table of Contents
1. [Business Problem](#-business-problem)
2. [Dataset](#-dataset)
3. [Tech Stack](#-tech-stack)
4. [Workflow](#-workflow)
5. [SQL Analysis](#-sql-analysis)
6. [Key Insights](#-key-insights)
7. [Dashboard](#-dashboard)
8. [Business Recommendations](#-business-recommendations)
9. [Limitations](#-limitations)
10. [Project Structure](#-project-structure)
11. [How to Run](#-how-to-run)

---

## 🎯 Business Problem

A retailer wants to understand **who is buying, what they buy, and what drives higher spend** so it can make better decisions on subscriptions, discounts, loyalty programs and marketing. This project answers questions such as:

- Which customer groups generate the most revenue?
- Do subscribers spend more than non-subscribers?
- Which products are best rated, best selling, or most dependent on discounts?
- How loyal is the customer base?

## 📂 Dataset

| Item | Detail |
|---|---|
| Rows | 3,900 purchases |
| Columns | 18 (original) |
| Missing data | 37 values in `Review Rating` |

**Feature groups**
- **Demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
- **Behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method

## 🧰 Tech Stack

- **Python** (pandas, SQLAlchemy / psycopg2) for cleaning and feature engineering
- **PostgreSQL** for business-question analysis
- **Power BI** for the interactive dashboard

## 🔄 Workflow

### 1. Data preparation (Python)
- Loaded the data with `pandas` and inspected it with `df.info()` and `.describe()`
- **Missing values:** imputed `Review Rating` using the **median rating of each product category**
- **Standardization:** renamed all columns to `snake_case`
- **Feature engineering:**
  - `age_group`: customer ages binned into Young Adult, Adult, Middle-aged, Senior
  - `purchase_frequency_days`: numeric version of the purchase frequency field
- **Consistency check:** found `discount_applied` and `promo_code_used` redundant and dropped `promo_code_used`
- **Database load:** pushed the cleaned DataFrame into PostgreSQL

### 2. Analysis (SQL)
Ten business questions answered with SQL (see below).

### 3. Visualization (Power BI)
Interactive dashboard with filters for subscription status, gender, category and shipping type.

## 🗄️ SQL Analysis

| # | Business Question | Technique / Output |
|---|---|---|
| 1 | Revenue by gender | Aggregation by `gender` |
| 2 | High-spending customers who used discounts | Subquery vs. average purchase amount (839 customers) |
| 3 | Top 5 products by average rating | `AVG` + `ORDER BY` + `LIMIT` |
| 4 | Standard vs. Express shipping, average purchase | Group comparison |
| 5 | Subscribers vs. non-subscribers (spend and revenue) | Aggregation by `subscription_status` |
| 6 | 5 most discount-dependent products | Discount rate per product |
| 7 | Customer segmentation: New / Returning / Loyal | `CASE WHEN` on purchase history |
| 8 | Top 3 products per category | Window function (`ROW_NUMBER` / `RANK`) |
| 9 | Are repeat buyers (>5 purchases) more likely to subscribe? | Filter + group |
| 10 | Revenue by age group | Aggregation by `age_group` |

## 💡 Key Insights

**Revenue and customers**
- Total revenue is about **$233K**; average purchase is **$59.76** and average review rating is **3.75**.
- **Male customers generate $157,890 vs. $75,191 for female customers** (about 68% vs. 32%), roughly in line with their share of the customer base (2,652 of 3,900 are male).
- **Young Adults** contribute the most revenue ($62,143), but all four age groups are close ($55.7K to $62.1K), so age alone is not a strong differentiator.
- **Clothing** is the top category by revenue and sales volume, followed by Accessories, Footwear and Outerwear.

**Subscriptions**
- Only **27% of customers (1,053)** are subscribers.
- Subscribers and non-subscribers spend about the same per purchase (**$59.49 vs. $59.87**), so subscription is not currently driving higher spend.
- Among customers with more than 5 purchases, 958 are subscribers and 2,518 are not, so there is a large pool of loyal non-subscribers to target.

**Loyalty**
- **3,116 Loyal**, 701 Returning and 83 New customers. The base is heavily repeat-oriented; acquisition of new customers is low.

**Products and discounts**
- Highest rated: Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78).
- Most discount-dependent: Hat (50.0%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%).
- Top sellers: Jewelry (Accessories), Blouse (Clothing), Sandals (Footwear), Jacket (Outerwear).

**Shipping**
- Express shipping averages **$60.48** vs. **$58.46** for Standard, a small gap.

## 📊 Dashboard

The Power BI dashboard shows KPI cards (customers, average purchase amount, average rating), subscription split, revenue and sales by category, and revenue and sales by age group, with slicers for subscription, gender, category and shipping type.

![Customer Behavior Dashboard](dashboard.png)

## ✅ Business Recommendations

1. **Boost subscriptions:** promote exclusive subscriber benefits; today subscribers do not spend more, so benefits should be designed to lift spend or frequency.
2. **Loyalty programs:** reward repeat buyers and move Returning customers into the Loyal segment.
3. **Review discount policy:** several products have close to half of their sales on discount, so balance volume gains against margin.
4. **Product positioning:** feature top-rated and best-selling products in campaigns.
5. **Targeted marketing:** focus on higher-revenue age groups and test express-shipping offers to confirm the uplift.

## ⚠️ Limitations

- Review ratings for 37 rows were imputed with category medians, which can slightly smooth real variation.
- Several differences (shipping type, subscription spend, age group revenue) are small; statistical testing would be needed before treating them as real effects.
- The dataset is a single snapshot with no purchase dates, so trend and seasonality analysis is limited.

## 📁 Project Structure

```
customer-shopping-behavior-analysis/
├── customer_shopping_behavior.csv   # cleaned dataset
├── business_queries.sql             # 10 PostgreSQL business queries
├── dashboard.png                    # Power BI dashboard screenshot
└── README.md
```

## 🚀 How to Run

1. Download `customer_shopping_behavior.csv` from this repo.
2. In PostgreSQL (pgAdmin or `psql`), create a table for the data and import the CSV (pgAdmin: right-click the table → Import/Export, or use `COPY`).
3. Run the queries in `customer_behavior_sql_queries.sql` to reproduce the results above.

## 👤 Author

Hey, I'm Sanket Pawar An Aspiring Data analyst
Connect with me [LinkedIn](https://www.linkedin.com/in/sanket-pawar-82344a43b)
