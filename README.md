# Azure Databricks Project

Concise data engineering pipeline that demonstrates a lakehouse pattern implemented as Databricks notebooks: ingest (landing), bronze, silver, and gold.

![Pipeline view](adf-pipeline.gif)

## Notebooks

- `notebooks/landingToBronze.ipynb`: Ingest raw files from the landing zone, add audit/control columns, and write data to a Bronze Delta table.
- `notebooks/bronzeToSilver.ipynb`: Read Bronze data, apply cleaning, deduplication and basic quality checks; write curated records to Silver and route invalid rows to a Silver errors table.
- `notebooks/silverToGold.ipynb`: Build the reporting model (star schema): populate dimension tables and the fact table for analytics.

![Architecture](Resources.jpg)

## How it works

1. Place raw files in your landing storage and run `landingToBronze.ipynb` to persist them as Delta in Bronze.
2. Run `bronzeToSilver.ipynb` to clean, deduplicate and merge data into Silver (with a separate errors table for rejected records).
3. Run `silverToGold.ipynb` to produce dimension and fact tables in the Gold layer ready for reporting.

Each notebook expects a few common Databricks widgets (examples found in the notebooks): `_pipeline_run_id`, `_processing_date`, and `_filename` (where applicable).

## Prerequisites

- Databricks workspace with access to the storage account where the Delta tables will live.
- Secrets or credentials configured in Databricks to access the storage account (the notebooks use `dbutils.secrets`).
- Import the notebooks from `notebooks/` into Databricks and run them in the order above.
