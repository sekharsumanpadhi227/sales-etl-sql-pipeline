# sales-etl-sql-pipeline
End-to-end Sales ETL pipeline using Python, Pandas, and SQL Server
## Project Architecture & Workflow

1. **Extract:** Loaded raw sales records from `sales_etl_practice_dataset.csv` in a Jupyter Notebook (`sales_etl_pipeline.ipynb`).
2. **Transform & Clean:** Standardized data types, handled missing values and outliers, and engineered `Total_Amount` across **1,200 records** and **11 columns**, saving the output to `cleaned_sales_data.csv`.
3. **Load:** Ingested the cleaned dataset into the `SalesETLDB` database (`dbo.sales_orders` table) in SQL Server.
4. **Analyze:** Ran SQL queries in SSMS to verify row counts and compute city-wise and category-level sales metrics.

---

## Tech Stack

* **Programming & Data Manipulation:** Python, Pandas, Jupyter Notebook
* **Database & Querying:** Microsoft SQL Server, SQL Server Management Studio (SSMS)
* **Version Control:** Git, GitHub, GitHub Desktop

---

## Repository Contents

| File / Folder | Description |
| :--- | :--- |
| `sales_etl_pipeline.ipynb` | End-to-end Python ETL notebook (cleaning, transformation, and SQL Server loading) |
| `cleaned_sales_data.csv` | Processed dataset (`1,200` rows, `11` columns) ready for analysis |
| `sales_etl_practice_dataset.csv` | Raw input sales dataset used to build and test the pipeline |
| `README.md` | Project documentation and overview |

---

## Sample SQL Verification Queries

```sql
-- Verify total loaded records
SELECT COUNT(*) AS Total_Rows
FROM SalesETLDB.dbo.sales_orders;

-- City-wise total sales summary
SELECT City, SUM(Total_Amount) AS Total_Sales
FROM SalesETLDB.dbo.sales_orders
GROUP BY City
ORDER BY Total_Sales DESC;
