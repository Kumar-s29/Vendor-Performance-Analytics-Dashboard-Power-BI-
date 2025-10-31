# Vendor Performance Analysis System

![Workflow](Workflow.png)

---

## Project Overview

This analytics project evaluates vendor relationships and performance metrics for wholesale/retail operations. The analysis identifies profitable vendor partnerships, uncovers inventory management challenges, detects pricing anomalies, and provides data-driven recommendations for business optimization.

---

## Core Objectives

- Evaluate vendor performance across multiple KPIs
- Identify slow-moving and obsolete stock
- Analyze pricing discrepancies and margin impacts
- Assess the relationship between purchase volume and profitability
- Deliver actionable insights through comprehensive data analysis

---

## Key Features

- Multi-dimensional vendor performance assessment
- Inventory turnover and aging analysis
- Price variance detection and impact quantification
- Bulk purchase effectiveness evaluation
- Interactive dashboard for stakeholder decision-making

---

## Business Value

Organizations need to understand:

- Which vendor partnerships drive profitability versus those that diminish margins?
- Where are revenue leakages occurring — pricing strategies, inventory management, or procurement practices?
- How can vendor relationships be strategically optimized?

This analytical framework addresses these critical business questions through systematic data exploration and visualization.

---

## Technical Workflow

1. **Data Integration**  
   Import CSV files into SQLite database using Python with comprehensive logging and error management.
2. **Data Transformation**  
   Leverage SQL queries and Pandas operations for data cleaning, joining, and transformation.
3. **Performance Analytics**  
   Compute critical metrics including profit margins, revenue trends, inventory health, and vendor scorecards.
4. **Interactive Reporting**  
   Create Power BI visualizations for intuitive business intelligence consumption.

---

## Dataset Components

- Initial and final period inventory snapshots
- Vendor procurement records with pricing details
- Granular product-level sales transactions
- Comprehensive vendor billing information

All source files are consolidated within a normalized SQLite database structure.

---

## Key Files

| File                              | Description                                                       |
| --------------------------------- | ----------------------------------------------------------------- |
| `Ingestion.ipynb`                 | Data pipeline for importing CSVs into SQLite with validation      |
| `Exploratory Data Analysis.ipynb` | Data quality checks and exploratory analysis using Pandas and SQL |
| `Vendor Performance.ipynb`        | Comprehensive vendor and brand performance metrics                |
| `inventory.db`                    | Centralized SQLite database for analytical queries                |
| `final_table.csv`                 | Processed dataset exported for visualization tools                |
| `Workflow.png`                    | Architecture diagram illustrating the data flow                   |
| `Dashboard.gif`                   | Visual preview of the Power BI reporting interface                |

---

## Technical Implementation Examples

**Database Setup & Import**

```python
import pandas as pd
import sqlite3

# Establish database connection
database_conn = sqlite3.connect('inventory.db')
sales_data = pd.read_csv('data/sales.csv')
sales_data.to_sql('sales', database_conn, if_exists='replace', index=False)
```

**Data Preprocessing & Integration**

```python
sales_df = pd.read_sql('SELECT * FROM sales', database_conn)
purchases_df = pd.read_sql('SELECT * FROM purchases', database_conn)
combined_data = pd.merge(sales_df, purchases_df, on='product_id', how='left')
combined_data = combined_data.dropna()
combined_data['date'] = pd.to_datetime(combined_data['date'])
```

**Vendor Performance Calculation**

```python
vendor_metrics = combined_data.groupby('vendor_name')['sales_amount'].sum().reset_index()
leading_vendors = vendor_metrics.sort_values(by='sales_amount', ascending=False).head(5)
```

**Data Export for Visualization**

```python
combined_data.to_csv('final_table.csv', index=False)
```

---

## Technical Skills Applied

- SQL database operations (table joins, data filtering, aggregations)
- Python programming (error handling, logging frameworks, batch processing)
- Data manipulation and analysis using Pandas library
- Business intelligence visualization with Power BI
- Translating business requirements into analytical solutions

---

## Dashboard Overview

![Dashboard](Dashboard.gif)

Dynamic Power BI interface providing insights into revenue performance, procurement analysis, profitability metrics, and vendor health indicators.

---

## Setup Instructions

1. **Environment Setup**

   ```bash
   pip install pandas numpy sqlite3
   ```

2. **Launch Analysis Environment**

   ```bash
   jupyter notebook
   ```

3. **Execute Notebooks Sequentially**

   - Start with `Ingestion.ipynb` to build the database
   - Proceed to `Exploratory Data Analysis.ipynb` for data quality assessment
   - Review `Vendor Performance.ipynb` for detailed vendor metrics (optional)

4. **Visualization Setup**
   - Import `final_table.csv` into Power BI Desktop
   - Configure data relationships and create visualizations

---

## Technologies Used

- **Python**: Data processing and analysis
- **Pandas & NumPy**: Data manipulation libraries
- **SQLite**: Relational database management
- **Jupyter Notebook**: Interactive development environment
- **Power BI**: Business intelligence and visualization platform

---

## Project Insights

This analysis provides actionable recommendations for:

- Optimizing vendor portfolio based on performance metrics
- Reducing inventory carrying costs through better stock management
- Improving procurement strategies to maximize margins
- Making data-informed decisions on vendor relationships

---
