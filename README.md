# Blinkit Sales Dashboard - Power BI Project

## Overview
This project is an interactive **Blinkit Sales Dashboard** created using **Power BI** to analyze sales performance, customer behavior, and product insights. The dashboard helps in understanding key business metrics through interactive visualizations and KPIs.

The project demonstrates skills in:
- Data Cleaning
- Data Transformation
- Data Visualization
- DAX Calculations
- Dashboard Designing
- Business Insights Generation

---

# Dashboard Preview

_Add dashboard screenshots here._

---

# Objectives

The main objectives of this dashboard are:

- Analyze total sales performance
- Track outlet-wise sales
- Identify top-performing product categories
- Analyze customer ratings
- Compare fat content and item types
- Visualize outlet establishment trends
- Generate actionable business insights

---

# Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Power BI | Dashboard creation |
| Power Query | Data cleaning & transformation |
| DAX | Measures & calculations |
| Excel / CSV | Dataset source |

---

# Features of Dashboard

## KPI Cards
- Total Sales
- Average Sales
- Number of Items
- Average Rating

## Visualizations
- Sales by Outlet Location
- Sales by Item Type
- Fat Content Analysis
- Outlet Size Analysis
- Outlet Type Comparison
- Year-wise Outlet Establishment Trend
- Item Visibility Analysis

## Interactive Elements
- Slicers
- Filters
- Dynamic charts
- Drill-down analysis

---

# Data Cleaning Process

The dataset was cleaned using **Power Query** with the following steps:

- Removed duplicate records
- Handled missing/null values
- Changed data types
- Renamed columns
- Created conditional columns
- Filtered unnecessary data

---

# DAX Measures Used

Some important DAX formulas used in this project:

```DAX
Total Sales = SUM(Sales[Sales Amount])
Average Sales = AVERAGE(Sales[Sales Amount])
Number of Items = COUNT(Sales[Item Identifier])
Average Rating = AVERAGE(Sales[Rating])
