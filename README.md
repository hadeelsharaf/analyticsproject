# Bike-share data warehouse on Azure Synapse

A star schema and ETL for bike-share trip and payment data, built on Azure. This was a course project on data warehousing with Azure.

## What it does

1. **Extract:** an Azure Synapse pipeline copies the source tables (riders, stations, trips, payments) from Azure Database for PostgreSQL to Blob Storage as text files.
2. **Load:** external staging tables in a Synapse SQL pool read those files.
3. **Transform:** CETAS (`CREATE EXTERNAL TABLE AS SELECT`) scripts build the dimension and fact tables from staging.

```mermaid
flowchart LR
    PG[(Azure PostgreSQL<br/>source tables)] -->|Synapse copy pipeline| BLOB[Blob Storage<br/>text files]
    BLOB --> STG[Staging external tables]
    STG -->|CETAS| DIM[Dimensions]
    STG -->|CETAS| FACT[Facts]
    DIM --> FACT
```

## Star schema

| Table | Type | Main columns |
|---|---|---|
| `Fact_Trip` | Fact | rider, start and end station, date, trip duration (minutes), rider age, ride type |
| `Fact_Payment` | Fact | rider, payment date, amount |
| `Dim_Rider` | Dimension | name, address, birthday |
| `Dim_Station` | Dimension | name, latitude, longitude |
| `Dim_Date` | Dimension | date key, day, week, month, quarter, year, weekend flag |

A draft `dim_account` script is included. It was not built because the source had no account data.

## Repository layout

| Folder | What is in it |
|---|---|
| `pipeline/` | The Synapse copy pipeline (a ForEach over source tables) |
| `dataset/` | Source and destination dataset definitions |
| `linkedService/` | Connections to PostgreSQL, Blob Storage and the SQL pools (no secrets stored) |
| `sqlscript/` | Staging, dimension and fact SQL scripts |
| `Model databases.pdf` | Draft schema diagram |
| `*.PNG` | Screenshots of the Blob Storage containers |

## Tools

Azure Synapse Analytics (pipelines and SQL pools), Azure Blob Storage / Data Lake, Azure Database for PostgreSQL, T-SQL.
