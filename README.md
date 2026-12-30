

# 📦 Supply Chain Analytics Dashboard

<p align="center">
&#x20; An End-to-End Supply Chain Analytics Project using Python, SQL Server, and Power BI
</p>

<p align="center">
&#x20; <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=for-the-badge&logo=powerbi" />
&#x20; <img src="https://img.shields.io/badge/SQL%20Server-Database-red?style=for-the-badge&logo=microsoftsqlserver" />
&#x20; <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge&logo=python" />
&#x20; <img src="https://img.shields.io/badge/Pandas-Data%20Cleaning-purple?style=for-the-badge&logo=pandas" />
&#x20; <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 📊 Dashboard Preview

<p align="center">
&#x20; <img src="Screenshots/Executive_Overview.png" width="100%" alt="Supply Chain Executive Overview Dashboard"/>
</p>

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Project Objectives](#-project-objectives)
4. [Dashboard Pages](#-dashboard-pages)
5. [Key Business Insights](#-key-business-insights)
6. [Dataset Description](#-dataset-description)
7. [Data Cleaning and Preparation](#-data-cleaning-and-preparation)
8. [SQL Analysis](#-sql-analysis)
9. [Key Performance Indicators](#-key-performance-indicators)
10. [Tools and Technologies](#-tools-and-technologies)
11. [Repository Structure](#-repository-structure)
12. [How to Use](#-how-to-use)
13. [Author](#-author)

---

## 📌 Project Overview

The **Supply Chain Analytics Dashboard** is an end-to-end data analytics project designed to analyze and monitor key supply chain operations, including procurement, inventory management, supplier performance, logistics, product profitability, and business risks.

The project integrates Python for data cleaning and exploratory analysis, SQL Server for relational database management and business analysis, and Power BI for interactive reporting and visualization.

The analysis combines seven interconnected datasets covering sales orders, purchase orders, inventory, returns, products, suppliers, and warehouses.

The final dashboard provides business stakeholders with insights into operational efficiency, inventory availability, supplier reliability, delivery performance, sales profitability, and potential supply chain risks.

## 🎯 Business Problem

Supply chain operations involve multiple interconnected activities, from supplier procurement and inventory storage to order fulfillment, logistics, and product returns.

Without centralized reporting and proper analysis, businesses may face challenges such as:

- Inventory shortages and stockouts across warehouses.
- Excess inventory and inefficient stock utilization.
- Supplier delivery delays and procurement inefficiencies.
- Poor customer order fulfillment performance.
- Product returns affecting revenue.
- Limited visibility into product profitability.
- Difficulty identifying operational risks.

This project addresses these challenges by combining data from multiple supply chain functions into an integrated analytical solution.

## 🎯 Project Objectives

- Analyze overall sales performance and profitability.
- Monitor inventory availability and stock replenishment requirements.
- Evaluate supplier reliability and procurement performance.
- Measure warehouse processing and delivery efficiency.
- Identify profitable products and categories.
- Analyze product returns and operational risks.
- Perform data cleaning and validation using Python.
- Build a relational database and solve business questions using SQL Server.
- Provide interactive insights to support data-driven decisions.

---

## 📊 Dashboard Pages

The Power BI report contains six main analytical sections and an additional drill-through analysis page.

### 1. Executive Overview

Provides a consolidated view of overall supply chain performance.

**Key KPIs:**

- Net Sales
- Gross Margin %
- On-Time %
- Below Reorder Point %
- Delayed Rate
- Return Rate

**Visualizations:**

- Monthly Net Sales Trend
- Orders by Status
- Net Sales by Region
- Net Sales by Category

<p align="center">
&#x20; <img src="Screenshots/Executive_Overview.png" width="100%" alt="Executive Overview"/>
</p>

### 2. Inventory Analysis

Analyzes inventory availability, stock risks, and replenishment requirements across warehouses and product categories.

**Key KPIs:**

- Stock on Hand Latest
- Inventory Value Latest
- Stockout %
- Below ROP %
- Below Safety Stock %
- Overstock %

**Visualizations:**

- Warehouse vs Category Stock Risk
- Stock Status by Warehouse
- Inventory Value by Category
- Inventory Stock Trend
- Replenishment Action List

<p align="center">
&#x20; <img src="Screenshots/Inventory_Analysis.png" width="100%" alt="Inventory Analysis"/>
</p>

### 3. Supplier Performance

Evaluates supplier reliability, purchase order fulfillment, and delivery performance.

**Key KPIs:**

- Total Suppliers
- Supplier On-Time %
- Average Actual Lead Time
- PO Fill Rate
- Supplier Reliability Score

**Visualizations:**

- Supplier Performance Scorecard
- Supplier On-Time Performance
- Supplier Purchase Spend
- Supplier Delivery Performance

<p align="center">
  <img src="Screenshots/Supplier_Performance.png" width="100%" alt="Supplier Performance"/>
</p>

### 4. Logistics & Delivery

Analyzes order processing, transportation time, and warehouse-level delivery performance.

**Key KPIs:**

- Average Shipping Lag
- Average Transit Time
- Delayed Rate
- Cancellation Rate
- Perfect Order Rate
- Stale Open Orders

**Visualizations:**

- Warehouse Processing vs Transit Time
- Warehouse Service Failures
- Delayed Rate by Warehouse
- Stale In-Transit Orders

<p align="center">
&#x20; <img src="Screenshots/Logistics_Delivery.png" width="100%" alt="Logistics and Delivery"/>
</p>

### 5. Product & Profitability

Evaluates product-level and category-level financial performance.

**Key KPIs:**

- Gross Profit
- Gross Margin %
- Costed Coverage %
- Top-10 Share
- Markup %

**Visualizations:**

- Product Profitability Matrix
- Top 10 Products by Gross Profit
- Net Sales to Gross Profit Breakdown
- Gross Margin % by Category

<p align="center">
&#x20; <img src="Screenshots/Product_Profitability.png" width="100%" alt="Product and Profitability"/>
</p>

### 6. Risk & Business Insights

Identifies procurement, inventory, supplier, and return-related operational risks.

**Key KPIs:**

- Overdue Open POs
- Short-Shipped Quantity
- Below Safety Stock %
- Return Value
- Severe Supplier Delay Rate

**Visualizations:**

- Overdue Purchase Orders by Supplier
- Short-Shipped Quantity by Product & Warehouse
- Return Value by Product Category
- Return Value by Return Reason

<p align="center">
&#x20; <img src="Screenshots/Risk_Business_Insights.png" width="100%" alt="Risk and Business Insights"/>
</p>

### 7. Drill-through Analysis

Provides detailed product- and warehouse-level analysis through interactive drill-through functionality.

The drill-through experience supports investigation using product and warehouse context.

**Key information:**

- Latest Stock
- Inventory Value
- Reorder Gap
- Short-Shipped Quantity
- Purchase Order History
- Stock Movement vs Reorder Threshold
- Inventory Snapshot Details

<p align="center">
&#x20; <img src="Screenshots/Drillthrough_Analysis.png" width="100%" alt="Drill-through Analysis"/>
</p>

---

## 💡 Key Business Insights

| Area                 | Observation                                                |
| -------------------- | ---------------------------------------------------------- |
| Sales Performance    | Total Net Sales reached approximately 259M.                |
| Profitability        | Overall Gross Margin was approximately 35.5%.              |
| Order Delivery       | On-Time performance was approximately 35.8%.               |
| Inventory            | Below Reorder Point percentage was approximately 14.52%.   |
| Logistics            | Delayed Rate was approximately 11.7%.                      |
| Returns              | Overall Return Rate was approximately 3.0%.                |
| Supplier Performance | Average Supplier Reliability Score was approximately 84.0. |
| Inventory Risk       | Overstock percentage was approximately 44.53%.             |
| Procurement Risk     | 315 overdue open purchase orders were identified.          |

*Values represent the overall dashboard baseline and may change when report filters are applied. Currency is not specified in the source dataset.*

## 📂 Dataset Description

The project uses seven interconnected datasets representing different supply chain operations.

| Dataset         |    Records | Description                                                        |
| --------------- | ---------: | ------------------------------------------------------------------ |
| Suppliers       |         20 | Supplier information, country, lead time, and reliability score.   |
| Warehouses      |          8 | Warehouse information, location, zone, and capacity.               |
| Products        |        100 | Product details, category, supplier, cost, and selling price.      |
| Inventory       |     10,000 | Product stock snapshots, reorder points, and safety stock.         |
| Purchase Orders |      2,000 | Procurement quantities, supplier orders, and delivery information. |
| Sales Orders    |      6,000 | Customer orders, sales quantities, prices, and delivery status.    |
| Returns         |        300 | Returned products, quantities, dates, and return reasons.          |
| **Total**       | **18,428** | **Seven interconnected datasets.**                                 |

Both original and cleaned CSV datasets are maintained in the `Dataset` directory.

## 🧹 Data Cleaning and Preparation

Python and Pandas were used to perform exploratory data analysis, data quality validation, and data preparation.

**Key activities:**

- Imported and inspected all seven source datasets.
- Examined dataset dimensions, column names, data types, and descriptive statistics.
- Analyzed missing values and duplicate records.
- Validated unique identifiers across datasets.
- Identified negative inventory and quantity values.
- Standardized categorical values such as order statuses and return reasons.
- Converted date columns into appropriate datetime formats.
- Converted inventory quantity columns into nullable integer types.
- Investigated invalid and inconsistent data values.
- Exported cleaned datasets for downstream analysis.

**Output:** Seven cleaned CSV datasets saved in the `Dataset/processed/` directory.

## 🗄️ SQL Analysis

SQL Server Management Studio (SSMS) was used to create and manage the `SUPPLY_CHAIN_ANALYSIS_DB` relational database.

**Key activities:**

- Created the `SUPPLY_CHAIN_ANALYSIS_DB` database.
- Loaded the seven datasets into corresponding SQL Server tables.
- Validated primary-key uniqueness and duplicate records.
- Created primary key constraints for the database tables.
- Established foreign key relationships between related supply chain entities.
- Performed data validation and integrity checks.
- Used joins, CTEs, aggregate functions, CASE statements, and window functions.
- Developed business queries to investigate operational performance.

**Business analysis areas:**

1. Stockout Frequency Analysis
2. Reorder Point Breach Analysis
3. Inventory Turnover Analysis
4. ABC Product Classification
5. Supplier Performance Analysis
6. Procurement Lead Time Analysis
7. Sales Order Delivery Performance
8. Sales Revenue and Product Return Analysis
9. Warehouse Inventory Capacity & Utilization
10. Inventory Aging and Slow-Moving Stock
11. Purchase Order Fulfillment Analysis
12. Sales and Procurement Demand Alignment
13. Product Profitability Analysis

## 📈 Key Performance Indicators

| KPI                        | Description                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Net Sales                  | Total sales revenue after applicable adjustments.                                                                                |
| Gross Profit               | Net sales less cost of goods sold.                                                                                               |
| Gross Margin %             | Gross profit as a percentage of net sales.                                                                                       |
| On-Time %                  | On-time purchase orders divided by purchase orders with a valid, nonblank on-time classification.                                |
| Stockout %                 | Percentage of inventory observations classified as stockouts.                                                                    |
| Below ROP %                | Percentage of eligible inventory observations below the reorder point.                                                           |
| Below Safety Stock %       | Percentage of inventory observations below safety stock.                                                                         |
| Overstock %                | Percentage of inventory observations exceeding the defined overstock threshold.                                                  |
| Delayed Rate               | Delayed sales orders divided by the combined count of delivered and delayed sales orders.                                        |
| Return Rate                | Returned quantity divided by total sales quantity for orders with Delivered or Delayed status.                                   |
| PO Fill Rate               | Received purchase quantity as a percentage of ordered quantity for eligible purchase orders.                                     |
| Supplier Reliability Score | Average supplier reliability score from the source data.                                                                         |
| Average Actual Lead Time   | Average number of days taken to fulfil purchase orders.                                                                          |
| Perfect Order Rate         | Sales order rows marked Delivered with no matching return, divided by sales order rows not marked In Transit; used as a delivery-and-return-based proxy. |
| Severe Supplier Delay Rate | Percentage of eligible purchase orders with delivery delays exceeding five days.                                                 |

**KPI calculation notes:**

- **On-Time %:** Uses purchase orders with a nonblank `Is_OnTime` classification as the denominator.
- **Delayed Rate:** Uses delivered and delayed sales orders as the denominator; cancelled and other statuses are excluded.
- **Return Rate:** This is a quantity-based metric, not a count of returned orders. It compares `Return Qty` against total sales quantity for Delivered and Delayed orders.
- **Perfect Order Rate:** This is a proxy based on delivery status and matching return records. It does not measure every component of a complete perfect order, such as product quality or documentation accuracy.

## 🛠️ Tools and Technologies

| Tool             | Purpose                                     |
| ---------------- | ------------------------------------------- |
| Python           | Data cleaning and exploratory data analysis |
| Pandas           | Data manipulation and preparation           |
| NumPy            | Numerical operations                        |
| Jupyter Notebook | Python development environment              |
| SQL Server       | Relational database management              |
| SSMS             | SQL development and business queries        |
| Power BI Desktop | Interactive dashboard development           |
| Power Query      | Data transformation                         |
| DAX              | KPI calculations and business measures      |
| Excel / CSV      | Dataset storage and inspection              |
| Git & GitHub     | Version control and project documentation   |

## 📁 Repository Structure

```text
Supply-Chain-Analytics/
│
├── Dataset/
│   ├── processed/
│   │   ├── inventory_cleaned.csv
│   │   ├── products_cleaned.csv
│   │   ├── purchase_orders_cleaned.csv
│   │   ├── returns_cleaned.csv
│   │   ├── sales_orders_cleaned.csv
│   │   ├── suppliers_cleaned.csv
│   │   └── warehouses_cleaned.csv
│   │
│   ├── inventory.csv
│   ├── products.csv
│   ├── purchase_orders.csv
│   ├── returns.csv
│   ├── sales_orders.csv
│   ├── suppliers.csv
│   └── warehouses.csv
│
├── PowerBI/
│   └── Supply_Chain_Analysis.pbix
│
├── python/
│   └── Supply Chain Analysis.ipynb
│
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Inventory_Analysis.png
│   ├── Supplier_Performance.png
│   ├── Logistics_Delivery.png
│   ├── Product_Profitability.png
│   ├── Risk_Business_Insights.png
│   └── Drillthrough_Analysis.png
│
├── SQL/
│   └── SUPPLY CHAIN ANALYSIS DATABASE.sql
│
├── .gitignore
└── README.md
```

## 🚀 How to Use

### 1. Clone the Repository

```bash
git clone https://github.com/boyinaviswanth/supply-chain-analytics.git

cd supply-chain-analytics
```

### 2. Explore the Python Notebook

Navigate to:

```text
python/Supply Chain Analysis.ipynb
```

Open it using Jupyter Notebook or JupyterLab.

Install the required Python libraries:

```bash
pip install pandas numpy jupyter
```

Ensure that the original CSV files are available at the paths expected by the notebook. Execute the notebook cells to explore, validate, clean, and export the datasets.

### 3. Run SQL Analysis

Navigate to:

```text
SQL/SUPPLY CHAIN ANALYSIS DATABASE.sql
```

1. Open SQL Server Management Studio.
2. Configure your SQL Server connection.
3. Create or select the `SUPPLY_CHAIN_ANALYSIS_DB` database.
4. Import the seven datasets into their corresponding tables.
5. Execute the database setup and constraint statements.
6. Run the data validation and business-analysis queries.

### 4. Open the Power BI Report

Navigate to:

```text
PowerBI/Supply_Chain_Analysis.pbix
```

Open the file using Power BI Desktop.

Update data source paths if required, refresh the data, and explore the six dashboard sections and drill-through analysis.

### 5. Dataset Configuration

If the Power BI report or Python notebook uses local file paths, update the source paths to match your local project directory before refreshing or executing the files.

---

## 👨‍💻 Author

**Viswanth Boyina**

B.Tech – Information Technology

- GitHub: [boyinaviswanth](https://github.com/boyinaviswanth)
- LinkedIn: [Viswanth Boyina](https://www.linkedin.com/in/boyinaviswanth/)

---

<p align="center">
&#x20; ⭐ If you find this project useful, consider giving it a star!
</p>

