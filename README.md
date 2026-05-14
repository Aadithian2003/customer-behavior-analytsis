# 🛍️ Customer Behavior Analysis

> End-to-end retail analytics project analyzing 3,900 transactions using **Python**, **MySQL**, and **Power BI** to uncover customer spending patterns, product preferences, and subscription behavior.

---

## 📌 Project Overview

This project simulates a corporate-grade analytics workflow — from raw data ingestion to an interactive executive dashboard. The goal is to translate transactional retail data into actionable business intelligence.

**Key questions answered:**
- Which customer segments drive the most revenue?
- Which products have the highest ratings and discount dependency?
- How do subscribers compare to non-subscribers in spending?
- Which age groups and shipping preferences correlate with higher spend?

---

## 🗂️ Repository Structure

```
📦 customer-behavior-analytsis
├── 📓 customer_behavior_python.ipynb                  # Python EDA & data cleaning
├── 🗄️  customer_behavior_sql.sql                       # MySQL business queries
├── 📊 customer_behavior_dashboard.pbix                # Power BI dashboard
├── 📄 Customer_Shopping_Behavior_Analysis.docx        # Full project report
└── 🗃️  customer_shopping_behavior.csv                  # Raw dataset
```

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data cleaning, EDA, feature engineering |
| MySQL | Business transaction analysis via SQL queries |
| Power BI | Interactive dashboard & visualization |
| Jupyter Notebook | End-to-end analysis environment |

---

## 📊 Dataset Summary

| Attribute | Detail |
|-----------|--------|
| Rows | 3,900 transactions |
| Columns | 18 features |
| Missing Data | 37 values in `review_rating` (imputed using category median) |

**Feature categories:**
- **Demographics** — Age, Gender, Location, Subscription Status
- **Purchase details** — Item, Category, Amount (USD), Season, Size, Color
- **Behavior** — Discount Applied, Previous Purchases, Frequency, Shipping Type, Review Rating

---

## 🐍 Python — EDA & Data Preparation

Steps performed in [`customer_behavior_python.ipynb`](customer_behavior_python.ipynb):

1. **Data loading** — Imported CSV using `pandas`
2. **Initial exploration** — `df.info()` and `df.describe()` for structure and statistics
3. **Missing data handling** — Imputed `review_rating` nulls with per-category median
4. **Column standardization** — Renamed all columns to `snake_case`
5. **Feature engineering:**
   - `age_group` — binned customer ages into cohorts (Young Adult, Adult, Middle-aged, Senior)
   - `purchase_frequency_days` — derived from purchase frequency labels
6. **Redundancy check** — Confirmed `discount_applied` and `promo_code_used` were redundant; dropped `promo_code_used`
7. **Database integration** — Loaded cleaned DataFrame into MySQL for SQL analysis

---

## 🗄️ MySQL — Business Queries

Ten business questions answered in [`customer_behavior_sql.sql`](customer_behavior_sql.sql):

| # | Query | Key Finding |
|---|-------|-------------|
| 1 | Revenue by Gender | Males generated $157,890 vs females $75,191 |
| 2 | High-Spending Discount Users | 839 customers used discounts but spent above average |
| 3 | Top 5 Products by Rating | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Skirt (3.78) |
| 4 | Shipping Type Comparison | Express ($60.48) slightly outperforms Standard ($58.46) |
| 5 | Subscribers vs. Non-Subscribers | Similar avg spend (~$59.60); non-subscribers contribute 73% of revenue |
| 6 | Discount-Dependent Products | Hat (50%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%), Pants (47.4%) |
| 7 | Customer Segmentation | 3,116 Loyal · 701 Returning · 83 New |
| 8 | Top 3 Products per Category | Jewelry, Blouse, Sandals, Jacket lead their categories |
| 9 | Repeat Buyers & Subscriptions | 2,518 repeat buyers are non-subscribers vs 958 subscribers |
| 10 | Revenue by Age Group | Young Adults ($62,143) > Middle-aged ($59,197) > Adults ($55,978) > Seniors ($55,763) |

---

## 📈 Power BI Dashboard

The interactive dashboard ([`customer_behavior_dashboard.pbix`](customer_behavior_dashboard.pbix)) includes:

**KPI Cards**
- 📦 3.9K total customers
- 💵 $59.76 average purchase amount
- ⭐ 3.75 average review rating

**Visualizations**
- Subscription status split (Yes 27% / No 73%)
- Revenue and sales volume by product category
- Revenue and sales volume by age group
- Filters: Subscription Status, Gender, Category, Shipping Type

---

## 💡 Business Recommendations

| Recommendation | Rationale |
|----------------|-----------|
| **Boost subscriptions** | Only 27% of customers subscribe; targeted perks could convert repeat buyers |
| **Loyalty programs** | 80% of customers are already Loyal — reward them to protect retention |
| **Revisit discount policy** | Top discounted items (Hat, Sneakers) risk margin erosion at ~50% discount rates |
| **Promote top-rated products** | Gloves, Sandals, and Boots have the highest ratings — ideal for campaigns |
| **Target Young Adults** | Highest revenue cohort ($62K); prioritize in paid acquisition and remarketing |
| **Express shipping upsell** | Express users spend ~$2 more per transaction on average |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Aadithian2003/customer-behavior-analytsis.git
cd customer-behavior-analytsis
```

### 2. Run the Python notebook
Open `customer_behavior_python.ipynb` in Jupyter and run all cells to clean and explore the data, engineer new features, and load the cleaned data into MySQL.

### 3. Run SQL queries
- Create a database in MySQL
- Open `customer_behavior_sql.sql`
- Run the queries to answer the 10 business questions

### 4. Open the Power BI dashboard
- Open `customer_behavior_dashboard.pbix` in Power BI Desktop
- Connect to your MySQL database if prompted
- Explore the interactive dashboard



