# Retail Sales Performance Dashboard

An interactive retail sales dashboard developed using **Microsoft Excel and Tableau Desktop** to analyze transaction performance, monitor key business performance indicators, and identify sales patterns across product categories, regions, and order statuses.

Live Demo: https://public.tableau.com/shared/4YCJ8CSFG?:display_count=n&:origin=viz_share_link

## 1. Introduction

Retail businesses generate transaction data that can provide valuable insights into sales performance, customer purchasing activity, and operational outcomes.

This project focuses on analyzing retail transaction data throughout 2025. The analysis transforms raw transaction records into structured, analysis-ready data and presents the results through an interactive Tableau dashboard.

The dashboard provides an overview of overall sales performance, monthly sales trends, product category contributions, regional performance, and order status distribution.

## 2. Problem Statement

The business needs to understand several aspects of its retail performance:

- How much net sales revenue was generated during the analysis period?
- How do sales fluctuate from month to month?
- Which product categories contribute the most to total net sales?
- Which geographical regions generate the highest sales?
- What proportion of transactions are completed, cancelled, pending, or returned?
- How can these metrics be presented through an interactive dashboard to support business monitoring?

## 3. Skills Demonstrated

- Data cleaning and validation using Microsoft Excel
- Data preparation and data processing
- Exploratory Data Analysis (EDA)
- KPI development and calculation
- Business performance analysis
- Data visualization using Tableau Desktop
- Interactive dashboard development
- Business insight generation and interpretation

## 4. Data Overview

The project uses a simulated retail transaction dataset covering January–December 2025.

### Dataset Summary

| Attribute | Description |
|---|---:|
| Total Transactions | 1,500 |
| Analysis Period | January–December 2025 |
| Products | 50 |
| Product Categories | 5 |
| Customers | 250 |
| Regions | 6 |

The dataset contains transaction-related information, including:

- Order IDs and transaction dates
- Product IDs, product names, and categories
- Customer information
- Product quantities and unit prices
- Net sales values
- Sales channels and payment methods
- Branches and geographical regions
- Order statuses

## 5. Data Preparation

Data preparation was performed using Microsoft Excel before the dataset was connected to Tableau Desktop.

The preparation process included:

1. Reviewing the dataset structure and identifying relevant variables.
2. Checking data completeness and consistency.
3. Validating product information and transaction-related values.
4. Ensuring appropriate data types and formats for date, numerical, and categorical variables.
5. Preparing the processed dataset for visualization and analysis in Tableau.

## 6. Key Performance Indicators (KPIs)

Four primary KPIs were developed to monitor overall retail sales performance.

| KPI | Result |
|---|---:|
| Total Net Sales | Rp729,263,000 |
| Total Orders | 1,500 |
| Completed Orders | 1,181 |
| Average Order Value | Rp617,496 |

### KPI Definitions

**Total Net Sales**

Calculates the total net sales generated from retail transactions.

```text
Total Net Sales = SUM(Net Sales)
```

**Total Orders**

Counts the distinct number of order IDs.

```text
Total Orders = COUNTD(Order ID)
```

**Completed Orders**

Counts distinct orders with a Completed status.

```text
Completed Orders =
COUNTD(IF Order Status = "Completed"
THEN Order ID END)
```

**Average Order Value (AOV)**

Calculates the average net sales value per completed order.

```text
AOV = Total Net Sales / Completed Orders
```

## 7. Analysis & Visualization

The dashboard consists of four main analytical visualizations.

### 7.1 Monthly Net Sales Trend

A line chart was developed to monitor monthly net sales fluctuations throughout 2025.

**Key Findings:**
- December recorded the highest monthly net sales.
- July recorded the lowest monthly net sales.
- Sales fluctuated throughout the year, indicating variations in monthly retail performance.

### 7.2 Net Sales by Product Category

A horizontal bar chart compares net sales contributions across five product categories.

| Product Category | Net Sales |
|---|---:|
| Electronics | Rp354,294,000 |
| Fashion | Rp140,209,000 |
| Home & Living | Rp121,836,000 |
| Beauty | Rp75,556,000 |
| Groceries | Rp37,368,000 |

**Key Findings:**
- Electronics generated the highest net sales.
- Fashion ranked second, followed by Home & Living.
- Groceries recorded the lowest net sales.

### 7.3 Net Sales by Region

A bar chart was developed to compare sales performance across six geographical regions.

| Region | Net Sales |
|---|---:|
| Jabodetabek | Rp298,441,000 |
| Central Java | Rp133,012,000 |
| East Java | Rp109,094,000 |
| Sumatra | Rp70,908,000 |
| Sulawesi | Rp66,214,000 |
| West Java | Rp51,594,000 |

**Key Findings:**
- Jabodetabek recorded the highest net sales.
- Central Java and East Java ranked second and third.
- West Java recorded the lowest net sales.

### 7.4 Order Status Distribution

A donut chart was developed to visualize transaction outcomes based on order status.

| Order Status | Orders | Percentage |
|---|---:|---:|
| Completed | 1,181 | 78.73% |
| Cancelled | 133 | 8.87% |
| Pending | 107 | 7.13% |
| Returned | 79 | 5.27% |
| **Total** | **1,500** | **100%** |

**Key Findings:**
- Completed orders accounted for 78.73% of total transactions.
- Cancelled orders represented 8.87%.
- Pending and Returned orders accounted for 7.13% and 5.27%, respectively.

## 8. Dashboard Design & Interactivity

The final dashboard integrates the four KPI indicators and four analytical visualizations into a single interactive reporting interface.

### Dashboard Components
<img width="1154" height="708" alt="Retail Sales Dashboard" src="https://github.com/user-attachments/assets/ddd995a3-aecf-4b3e-b59b-cd9a4c7ae02d" />

| Component | Purpose |
|---|---|
| KPI Overview | Displays overall sales performance indicators |
| Monthly Net Sales Trend | Monitors monthly sales fluctuations |
| Product Category Analysis | Compares sales contributions by category |
| Regional Sales Analysis | Identifies differences in regional performance |
| Order Status Distribution | Monitors transaction outcomes |

### Interactive Filters

The dashboard includes three interactive filters:

- **Category:** Explore sales performance by product category.
- **Region:** Analyze sales across geographical regions.
- **Order Status:** Examine transaction performance based on order outcomes.

These filters allow users to explore different data segments and evaluate sales performance dynamically.

## 9. Business Insights

Based on the dashboard analysis, several business insights can be identified:

1. **Product Performance:** Electronics is the leading product category and contributes the largest share of total net sales.
2. **Regional Performance:** Jabodetabek is the strongest sales region, indicating its significant contribution to overall retail revenue.
3. **Sales Trends:** Monthly sales fluctuate throughout the year, with December recording the highest sales.
4. **Order Management:** Although most transactions are completed, cancelled, pending, and returned orders represent opportunities for further operational evaluation.

These findings can help businesses monitor sales performance, evaluate regional contributions, and identify areas requiring further investigation.

## 10. Conclusion

This project demonstrates how retail transaction data can be transformed into meaningful business insights through data preparation, KPI development, exploratory analysis, and interactive data visualization.

By combining Microsoft Excel for data preparation and Tableau Desktop for dashboard development, the project provides an accessible overview of retail sales performance and supports data-driven business monitoring.

The project strengthened practical skills in data processing, business analysis, KPI development, data visualization, and interactive dashboard design.

## 11. Project Contents

The repository contains the following project deliverables:

- `README.md` — Project documentation.
- `dashboard/` — Final Tableau dashboard screenshot and packaged workbook.
- `dataset/` — Dataset documentation.
- `documentation/` — Detailed project report in PDF format.

---

**Project Category:** Data Analytics & Business Intelligence  
**Tools:** Microsoft Excel, Tableau Desktop  
**Analysis Period:** January–December 2025  
**Dataset:** Simulated Retail Transaction Dataset

*Note: This is an independent portfolio project using simulated data for educational and demonstration purposes. The dataset does not represent actual company transactions.*
