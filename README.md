cat <<EOF > README.md
# Mini Analytics Data Warehouse

## Project Overview
This is a mini data warehouse project demonstrating a simple end-to-end ETL workflow using PostgreSQL.  
Data is taken from a CSV file, transformed, and aggregated for analytics.

## Project Structure
mini-data-warehouse/
├── data/
│   └── raw_sales.csv          # Source CSV data
├── sql/
│   ├── 01_raw.sql             # Create raw table
│   ├── 02_staging.sql         # Create staging table with transformations
│   ├── 03_warehouse.sql       # Create warehouse/fact table with aggregations
│   └── 04_analytics.sql       # Queries for analytics insights
└── README.md

## Workflow
1. **Raw Layer** – Load CSV data into `raw_sales` table  
2. **Staging Layer** – Clean data and calculate `total_amount` in `stg_sales`  
3. **Warehouse Layer** – Aggregate data in `fact_sales`  
4. **Analytics Queries** – Generate insights:
   - Sales by category  
   - Sales per customer  
   - Daily sales trend  

## How to Run
1. Install PostgreSQL and connect:
```bash
psql -d mini_dw
2. Run SQL scripts in order:
\i sql/01_raw.sql
\i sql/02_staging.sql
\i sql/03_warehouse.sql
\i sql/04_analytics.sql

