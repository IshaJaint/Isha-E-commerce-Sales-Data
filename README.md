# Isha-E-commerce-Sales-Data
ISHA Ecommerce Sales Dashboard – Data Analysis Project
1. Overview

This project focuses on analyzing ecommerce sales performance using data analytics and visualization techniques.

The objective is to evaluate sales, profit, customer behavior, product performance, and payment trends to support data-driven business decisions.

The project demonstrates:

Data cleaning and transformation

Exploratory Data Analysis (EDA)

KPI creation

Interactive dashboard development in Power BI

Business insight generation

2. Dataset

Domain: Ecommerce Sales Data

Format: CSV / Excel

Level: Transaction-level data

Key Columns:

Order Date

Customer Name

State

Category & Sub-Category

Quantity

Amount (Sales)

Profit

Payment Mode

The dataset contains sales transactions across multiple product categories and payment types.

3. Tools & Technologies

Python (Pandas, NumPy) – Data cleaning & preprocessing

Matplotlib / Seaborn – Exploratory analysis

Power BI – Dashboard development

Jupyter Notebook – Data analysis environment

Excel (optional) – Initial data review

4. Project Steps
Step 1: Data Loading

Imported dataset into Python

Checked shape, column names, and data types

Generated summary statistics

Step 2: Data Cleaning

Removed duplicates

Handled missing values

Standardized column names

Converted date fields to datetime format

Ensured numeric fields (Amount, Profit, Quantity) were correctly formatted

Step 3: Exploratory Data Analysis (EDA)

Total sales and profit trends

Category-wise performance

Customer contribution analysis

State-wise sales distribution

Payment method breakdown

Monthly profit analysis

Step 4: KPI Creation

Key metrics developed:

Total Sales (Amount): 13K

Total Profit: 1787

Total Quantity Sold: 206

Average Order Value (AOV): 4038

Step 5: Power BI Dashboard Development

Built an interactive dashboard including:

KPI Cards (Sales, Profit, Quantity, AOV)

Sales by State

Quantity by Category (Clothing, Electronics, Furniture)

Profit by Month (Monthly trend analysis)

Profit by Sub-Category

Sales by Customer Name

Payment Mode Distribution

Quarter & State Filters

5. Dashboard Features

Clean and professional dark theme layout

Interactive filters (Quarter, State)

Category-wise performance analysis

Sub-category profitability tracking

Customer-level sales insights

Payment behavior analysis

6. Key Insights

Clothing contributes the highest sales volume (58%).

Printers generate the highest profit among sub-categories.

COD (Cash on Delivery) is the most used payment method (34%).

Some months show negative profit, indicating cost or discount impact.

A small group of customers contribute significantly to revenue.

Sales performance varies by state.

7. Business Impact

This analysis helps in:

Identifying high-profit products

Improving inventory planning

Optimizing payment strategies

Reducing loss-making months

Targeting high-value customers

Supporting quarterly sales strategy

8. Project Structure
ecommerce-sales-dashboard/
│
├── data/
│   └── ecommerce_data.csv
│
├── notebooks/
│   └── sales_analysis.ipynb
│
├── powerbi/
│   └── isha_ecommerce_dashboard.pbix
│
├── report/
│   └── sales_insights_report.pdf
│
└── README.md
