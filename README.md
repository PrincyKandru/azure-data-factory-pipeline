# Azure Data Factory Copy Pipeline

A small Azure data pipeline that copies telecom customer data from **Azure Blob Storage** into an **Azure SQL Database**, using **Azure Data Factory**, on a daily schedule.

## What it does
1. Reads a CSV file (7,043 telecom customer records, IBM Telco dataset) from a Blob Storage container.
2. Empties the target table with a pre-copy script, so every run is safe to repeat and never creates duplicates.
3. Loads the records into the `dbo.telecom_churn` table in Azure SQL Database.
4. Runs automatically every day at 07:00 through a schedule trigger.

## Architecture
```
Azure Blob Storage (raw container, CSV)
        |
        v
Azure Data Factory (Copy activity, daily schedule trigger)
        |
        v
Azure SQL Database (dbo.telecom_churn)
```

## Azure services used
- Azure Blob Storage
- Azure Data Factory (linked services, datasets, Copy activity, schedule trigger)
- Azure SQL Database (free serverless offer)

## Key design choices
- **Repeatable load:** a pre-copy `TRUNCATE TABLE` script empties the table before each copy, so running the pipeline twice still gives 7,043 rows.
- **Pre-created table:** the target table is created in advance (see `create_table.sql`), so the Copy activity loads into an existing table.
- **Scheduling:** a schedule trigger runs the pipeline every day at 07:00.

## How I checked it
After each run I counted the rows in Azure SQL:
```sql
SELECT COUNT(*) AS total_rows FROM dbo.telecom_churn;
```
The result stayed at 7,043 after running the pipeline more than once.

## Files
- `create_table.sql` creates the target table.
- `pipeline.json` is the exported Data Factory pipeline definition.
- `screenshots/` shows the pipeline and a successful run.

## What I learned
- Connecting Azure services with linked services and datasets.
- Fixing sign-in problems between Data Factory and Azure SQL (SQL authentication, firewall settings, serverless database wake-up).
- Making a load idempotent so it can be scheduled safely.

## Related projects
- [Daily Weather Data Pipeline](https://github.com/PrincyKandru/daily-weather-pipeline) (Databricks, PySpark, scheduled Job)
- [Telecom Customer Churn Analysis](https://github.com/PrincyKandru/telecom-churn-analysis) (Databricks, Bronze/Silver/Gold)
