# Azure Data Factory PostgreSQL Ingestion Project

## Overview

This repository contains an Azure Data Factory (ADF) project that ingests data from PostgreSQL into Azure Data Lake Storage Gen2 as Parquet files, then orchestrates downstream Databricks jobs for landing, bronze, silver, and gold processing.

The pipeline is implemented using ADF JSON artifacts, including linked services, datasets, a parameterized pipeline, and a schedule trigger.

## Main Components

### Pipeline

- `pipeline/pl_postgres_ingestion.json`
  - `LookUpMetadataPostgres`: reads ingestion configuration from metadata table `metadata_postgres` using pipeline parameter `pipeline_name`.
  - `LoopThroughConfig`: iterates over metadata rows and performs incremental copy for each configured table.
    - `CopyPostgres`: copies incremental rows from the source table using `data_atualizacao` watermark logic.
    - `LookUpMaxDate`: retrieves the maximum `data_atualizacao` value for the table.
    - `UpdateWaterMark`: updates the metadata watermark in `metadata_postgres`.
  - `landingToBronze`, `bronzeToSilver`, `silverToGold`: chained Databricks jobs executed after the landing copy succeeds.

### Trigger

- `trigger/tr_postgres_ingestion_pipeline.json`
  - Schedule trigger type: `ScheduleTrigger`
  - Recurrence: every 12 hours
  - Start time: `2026-05-07T23:00:00` (W. Europe Standard Time)
  - Executes pipeline `pl_postgres_ingestion` with parameter `pipeline_name = pl_postgres_ingestion`

### Linked Services

- `linkedService/ls_postgres.json`
  - PostgreSQL source for main data ingestion
  - Connection details are defined in the linked service JSON and should not be exposed in documentation.

- `linkedService/metadata_postgres.json`
  - PostgreSQL source for ingestion metadata/watermark management
  - Connection details are defined in the linked service JSON and should not be exposed in documentation.

- `linkedService/ls_adls2.json`
  - Azure Data Lake Storage Gen2 sink
  - Storage account and filesystem details are defined in the linked service JSON and should not be exposed in documentation.

- `linkedService/ls_azure_databricks.json`
  - Azure Databricks integration for downstream processing
  - Uses Azure Key Vault secret `databricks-token` from `ls_azure_key_vault`

### Datasets

- `dataset/ds_postgres.json`
  - Generic PostgreSQL table dataset for source queries

- `dataset/ds_postgres_metadata.json`
  - PostgreSQL table dataset for `public.metadata_postgres`

- `dataset/ds_adls2.json`
  - Parquet dataset writing to ADLS Gen2
  - Path pattern: `landing-zone/<table_name>/<year>/<month>/<day>/<table_name>_yyyyMMddHHmmss.parquet`
  - Compression codec: `snappy`

## Data Flow

1. The schedule trigger fires every 12 hours.
2. The pipeline reads ingestion metadata from `metadata_postgres`.
3. For each configured table, the pipeline copies only new rows where `data_atualizacao` is greater than the stored watermark.
4. The new rows are written to ADLS Gen2 as Parquet files in a date-partitioned landing path.
5. After successful landing, three Databricks jobs run in sequence:
   - `landingToBronze`
   - `bronzeToSilver`
   - `silverToGold`

## Architecture Diagram

![PostgreSQL Ingestion Pipeline Architecture](assets/pl_postgres_ingestion_diagram.png)

## Deployment Files

- `publish_config.json`
- `projectadf1423/ARMTemplateForFactory.json`
- `projectadf1423/ARMTemplateParametersForFactory.json`
- `projectadf1423/globalParameters/projectadf1423_GlobalParameters.json`
- `projectadf1423/linkedTemplates/ArmTemplate_0.json`
- `projectadf1423/linkedTemplates/ArmTemplate_master.json`
- `projectadf1423/linkedTemplates/ArmTemplateParameters_master.json`
- `templates/pl_postgres_ingestion/manifest.json`
- `templates/pl_postgres_ingestion/pl_postgres_ingestion.json`
- `templates/pl_postgres_ingestion_module/manifest.json`
- `templates/pl_postgres_ingestion_module/pl_postgres_ingestion_module.json`

## Notes

- The project includes encrypted credentials in linked services. Do not expose these values in public repositories.
- The metadata-driven ingestion pattern allows adding or changing source tables by updating the `metadata_postgres` table.
- The pipeline parameter `pipeline_name` is used to select the metadata rows for this pipeline.

## Purpose

This project is designed for incremental ingestion from PostgreSQL into Azure Data Lake Storage Gen2 with a downstream Databricks processing pipeline for landing, bronze, silver, and gold data layers.