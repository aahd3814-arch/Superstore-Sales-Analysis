# Superstore Sales End-to-End Data Analysis Project

## 📌 Project Overview
An end-to-end data analysis project exploring retail sales performance across 9,800 orders using **MySQL**, **Microsoft Excel**, and **Power BI**. The workflow covers data cleaning, SQL aggregation, Excel validation, and interactive dashboard reporting.


## 🛠️ Tools & Workflow
1. **MySQL (via XAMPP / phpMyAdmin):**
   - Cleaned and structured raw sales records into a clean table (`clean_sales.sql`).
   - Performed exploratory aggregations for total sales, total orders, average order value, top cities, and product categories.
2. **Microsoft Excel:**
   - Validated SQL query outputs and built summary Pivot Tables (`SUPERSTORE_EXCEL_SUMMRY.xlsx`).
3. **Power BI Desktop:**
   - Connected the cleaned dataset, transformed date formats via Power Query, and built core DAX measures (`Total Sales`, `Total Orders`, `Avg Order Value`).
   - Designed an interactive 2-page report (`supersales_project.pbix`) with dynamic slicers.



## 📊 Key Metrics & Insights
- **Total Sales:** ~$2.26M
- **Total Orders:** ~9,800 orders
- **Average Order Value (AOV):** ~$230.77
- **Top Categories:** Technology leads overall revenue, followed closely by Furniture and Office Supplies.
- **Top Performing Cities & Segments:** New York City and Los Angeles generate the highest city-level sales, while the Consumer segment accounts for the largest share of revenue.



## 🖼️ Dashboard Preview

### 1. Sales Overview
![Sales Overview](Screenshot%2026-11-26%20113357.png
)

### 2. Regional & Customer Segments Analysis
![Regional and Segments](Regional&segments.png)

---

## 📂 Repository Structure
- `clean_sales.sql` — Cleaned SQL dataset and queries.
- `SUPERSTORE_EXCEL_SUMMRY.xlsx` — Excel validation and summary tables.
- `supersales_project.pbix` — Interactive Power BI Desktop report.
- `overview.png` & `Regional&segments.png` — Dashboard page screenshots.
