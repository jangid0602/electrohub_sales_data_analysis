
# ElectroHub — Sales, Profit & Promotion Analytics Dashboard

### Dashboard Link : `[Insert Power BI Service Link]`

## Problem Statement

This dashboard helps **ElectroHub** evaluate sales performance, promotional discounting, and profitability across products, categories, cities, and time periods[cite: 10]. By tracking revenue trends, top and bottom performing products, period-over-period comparisons, and order-level details, stakeholders can identify high-performing products and categories, assess the impact of discounts and promotions, and support data-driven commercial decisions[cite: 10].

### Business Requirements Covered

* **Top / Bottom 5 Products:** Identify the top 5 and bottom 5 products by Sales, Profit, and Quantity Sold[cite: 10].
* **Time-Series Trends:** Analyze how sales trends vary across daily, monthly, quarterly, and annual views[cite: 10].
* **Sales vs. Profit Relationship:** Visualize the relationship between sales and profit[cite: 10].
* **Period-over-Period Comparison:** Compare sales, profit, and quantity sold between any two user-selected periods[cite: 10].
* **Discount Category Analysis:** Track the average discount offered across each discount category[cite: 10].
* **Order Volume KPI:** Display the total number of orders[cite: 10].
* **Order-Level Drilldown / Table View:** Display Sales, Profit, Discount, Net Sales, and remaining order fields filterable by Product, Date, Customer ID, and Promotion Categories[cite: 10].
* **Geographic Performance:** Show sales distribution across different cities[cite: 10].

---

### Steps Followed

- **Step 1:** Imported raw data from Excel into Power BI Desktop (`[Insert Excel File / Sheet Names]`).
- **Step 2:** Opened Power Query Editor to inspect data types, clean fields, and prepare tables for modeling.
- **Step 3:** Performed joins/merges in Power Query and added conditional/custom columns to derive **Price per unit**, **Discount percentage**, **Total sales**, and **Net sales** (`Total sales - Discount value`), and applied the project's profit calculation rule (`[Specify profit formula or 10% margin assumption where cost data is not present]`).
- **Step 4:** Built the star-schema data model in Model view by connecting the fact table and dimension tables (such as Product, Customer, Promotion, and Date tables) on their respective keys.
- **Step 5:** Created DAX measures for key metrics (such as total sales, net sales, profit, quantity sold, total orders, average discount, and period comparisons) and configured relationships/measures to handle active and context-driven filtering across visuals.
- **Step 6:** Designed report pages in Report view with interactive slicers and visual filters (such as Product, Date, Customer ID, and Promotion Categories) and visuals covering top/bottom 5 products, time trends, sales vs. profit, period comparisons, city-wise sales, and order-level details[cite: 10].
- **Step 7:** Published the report to Power BI Service (`[Insert Workspace / Report Name]`).

---


# Report Snapshot (Power BI Desktop)

`![Report Desktop Snapshot]([Insert Power BI Desktop Screenshot Link])`
