# GoodCabs — Databricks Lakehouse Data Engineering Pipeline

A medallion-architecture (Bronze → Silver → Gold) data pipeline built on Databricks Lakeflow Declarative Pipelines, ingesting daily ride-hailing trip data and transforming it into analytics-ready fact tables per city.

## Architecture

![Architecture](docs/architecture.png)

- **Bronze**: Raw CSV trip exports ingested via Databricks Auto Loader (`cloudFiles`) from cloud object storage, with schema evolution handling and file-level lineage metadata (`file_name`, `ingest_datetime`).
- **Silver**: Cleaned, validated trips table with declared data quality expectations (`@dp.expect`) on date validity and rating ranges (1–10), upserted via Change Data Capture (SCD Type 1) keyed on trip ID. A separate calendar dimension table generates a full date spine with year/month/quarter/weekday/holiday attributes for India.
- **Gold**: A unified `fact_trips` view joining trips, city, and calendar dimensions, plus per-city gold views for 10 cities (Jaipur, Lucknow, Chandigarh, Coimbatore, Indore, Kochi, Mysore, Surat, Vadodara, Visakhapatnam) for city-level reporting.

## Tech Stack
- Databricks Lakeflow Declarative Pipelines (DLT)
- PySpark (Auto Loader, Structured Streaming)
- Delta Lake (Change Data Feed, Auto-Optimize, Auto-Compact)
- SQL (Gold layer views)
- Source data: daily CSV exports (Full Load + Incremental Load pattern)

## Repository Structure
```
data/     -- Sample trip CSV exports (Full Load + Incremental Load) and city reference data
src/
  bronze/ -- Auto Loader streaming ingestion
  silver/ -- Data quality expectations, CDC upsert logic, calendar dimension
  gold/   -- Fact table and per-city SQL views
  project_setup.ipynb -- Catalog/schema bootstrap notebook
docs/     -- Architecture diagram
```

## Notes
- `SOURCE_PATH` in `src/bronze/trips.py` points to an S3 location (`s3://goodcabs/data-store/trips`) used during development; no S3 bucket is currently active for this project.
- Adapted from the "End to End Data Engineering Project using Databricks Free Edition | Spark Declarative Pipelines" course by codebasics
