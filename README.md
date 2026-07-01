# 🛍️ Customer Shopping Behavior Analysis

An end-to-end **Data Analytics** project that analyzes customer shopping behavior to uncover purchasing trends, customer segments, and business insights. The project demonstrates the complete analytics workflow—from data cleaning and preprocessing to SQL analysis and interactive Power BI dashboard development.

---

## 📌 Project Overview

Retail businesses generate large amounts of customer transaction data every day. Analyzing this data helps businesses understand customer behavior, identify sales trends, and make informed decisions.

This project analyzes a retail customer shopping dataset containing approximately **3,900 customer transactions** and provides actionable insights using **Python, SQL, PostgreSQL, and Power BI**.

---

## 🎯 Problem Statement

The objective of this project is to analyze customer shopping behavior and answer important business questions such as:

- Which product categories generate the highest revenue?
- Which customer age groups spend the most?
- Does subscription membership affect purchasing behavior?
- Which shipping methods are preferred?
- How do discounts influence customer purchases?
- Which customers are the most valuable?

The insights generated from this analysis help businesses improve customer retention, optimize marketing campaigns, and increase overall sales.

---

# 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Data Cleaning & Preprocessing |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| PostgreSQL | Database Management |
| SQL | Business Analysis |
| Power BI | Dashboard & Data Visualization |
| DAX | KPI Calculations |
| Microsoft Excel | Initial Data Inspection |

---

# 📂 Dataset Information

- **Dataset:** Customer Shopping Behavior Dataset
- **Records:** ~3,900
- **Columns:** 18

### Sample Attributes

- Customer ID
- Age
- Gender
- Item Purchased
- Category
- Purchase Amount
- Location
- Size
- Color
- Season
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Promo Code Used
- Previous Purchases
- Payment Method
- Purchase Frequency

---

# 📊 Project Workflow

## Step 1 — Data Collection

Collected the customer shopping behavior dataset containing customer purchase information.

↓

## Step 2 — Data Cleaning & Preprocessing (Python)

Performed data cleaning using Python.

Tasks performed:

- Removed duplicate records
- Checked missing values
- Filled missing review ratings
- Standardized column names
- Converted data types
- Created new features
- Generated customer age groups
- Prepared clean dataset for analysis

Libraries Used:

- Pandas
- NumPy

↓

## Step 3 — Database Integration

Imported the cleaned dataset into PostgreSQL for further analysis.

↓

## Step 4 — SQL Business Analysis

Performed SQL analysis to answer business questions.

Examples:

- Revenue by Product Category
- Revenue by Gender
- Revenue by Age Group
- Subscription Analysis
- Shipping Analysis
- Discount Analysis
- Top Rated Products
- Loyal Customers
- Repeat Purchases
- Average Purchase Amount

SQL Concepts Used:

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- Aggregate Functions
- CASE Statements
- Subqueries
- Window Functions

↓

## Step 5 — Dashboard Development (Power BI)

Connected PostgreSQL with Power BI.

Created an interactive dashboard including:

- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue Analysis
- Category-wise Sales
- Customer Demographics
- Subscription Analysis
- Shipping Analysis
- Interactive Filters
- KPI Cards

↓

## Step 6 — Business Insights

Analyzed customer behavior and generated business recommendations.

---

# 📈 Dashboard Features

✔ Total Customers KPI

✔ Average Purchase Amount

✔ Average Review Rating

✔ Revenue by Product Category

✔ Sales by Category

✔ Revenue by Gender

✔ Revenue by Age Group

✔ Subscription Analysis

✔ Shipping Analysis

✔ Interactive Slicers

✔ Dynamic Visualizations

---

# 📊 Key Business Insights

- Subscribers spend more than non-subsscribers.
- Female customers contribute slightly higher revenue.
- Clothing and Accessories are among the highest-selling categories.
- Young Adult customers generate significant revenue.
- Express shipping customers have higher purchase amounts.
- Customer ratings influence repeat purchases.
- Discounts increase purchase frequency.

---

# 💡 Business Recommendations

- Increase customer subscription programs.
- Launch targeted marketing campaigns.
- Reward loyal customers through loyalty programs.
- Promote high-rated products.
- Optimize discount strategies.
- Improve customer engagement through personalized offers.

---

# 📚 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- SQL Query Writing
- PostgreSQL
- Power BI Dashboard Development
- Data Visualization
- KPI Design
- Business Intelligence
- Data Storytelling

---

# 📁 Project Structure

```
Customer-Shopping-Behavior-Analysis
│
├── Data
│   └── customer_shopping_behavior.csv
│
├── Python
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── SQL
│   └── customer_behavior_queries.sql
│
├── Dashboard
│   └── customer_behavior_dashboard.pbix
│
├── Report
│   └── Customer_Shopping_Behavior_Analysis.pdf
│
├── Presentation
│   └── Customer_Shopping_Behavior_Analysis.pptx
│
├── Images
│   └── dashboard.png
│
└── README.md
```

---

# 🚀 How to Run the Project

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-shopping-behavior-analysis.git
```

### Install Python Libraries

```bash
pip install pandas numpy
```

### Import Dataset into PostgreSQL

Create a PostgreSQL database and import the cleaned dataset.

### Execute SQL Queries

Run the SQL scripts available in the SQL folder.

### Open Power BI Dashboard

Open:

```
customer_behavior_dashboard.pbix
```

using **Power BI Desktop**.

---

# 📷 Dashboard Preview

<img width="623" height="350" alt="Screenshot 2026-07-01 162612" src="https://github.com/user-attachments/assets/b0ef19f1-124f-438e-b704-43d81b0ba73c" />




Example:

```
Images/dashboard.png
```

---

# 🎯 Learning Outcomes

Through this project, I gained hands-on experience in:

- Python for Data Analysis
- Data Cleaning & Transformation
- SQL for Business Analytics
- PostgreSQL Database Management
- Power BI Dashboard Development
- KPI Design
- Business Intelligence
- Data Visualization
- Business Decision-Making

---

# 🔮 Future Enhancements

- Predict customer purchasing behavior using Machine Learning
- Real-time dashboard integration
- Automated ETL pipeline
- Customer segmentation using clustering algorithms
- Sales forecasting using predictive analytics

---

# 👩‍💻 Author

**Komal Ambure**

📧 Email: komalambure40@gmail.com

💼 LinkedIn: linkedin.com/in/komal-ambure-7625b3292

🐙 GitHub: https://github.com/Ambure1024

---

## ⭐ If you found this project useful, don't forget to Star this repository!
