# 🚗 ETL Marketplace Data Pipeline

**Tools:** Python (Pandas, NumPy), Google BigQuery, Power BI / Looker Studio

## 📘 Project Description
Developed an end-to-end ETL pipeline to collect, clean, and load marketplace data (Craigslist car listings) into Google BigQuery for analytics and visualization.

### 🔧 Key Steps
- Extracted raw data from Kaggle in Google Colab.
- Cleaned and transformed data using Python.
- Loaded processed data into BigQuery Sandbox.
- Queried average prices and trends using SQL.
- Built a sample dashboard visualizing price insights.

### 📊 Sample Query
```sql
SELECT manufacturer, AVG(price) AS avg_price, AVG(car_age) AS avg_age
FROM `project_id.etl_demo.cleaned_cars`
GROUP BY manufacturer
ORDER BY avg_price DESC
LIMIT 10;
