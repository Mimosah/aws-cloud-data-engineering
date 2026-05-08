# AWS Cloud Data Engineering Capstone ☁️

> A three-part cloud data engineering capstone project building a serverless data lake on AWS to analyze global fishing catch data. Uses AWS Cloud9, S3, Glue, and Athena to ingest, transform, catalog, and query large-scale fisheries datasets.

---

## Academic Context

| | |
|---|---|
| **Institution** | George Washington University — School of Engineering and Applied Sciences |
| **Course** | EMSE 6586 |
| **Term** | Spring 2026 |
| **Author** | Mimosa Chapananga |
| **Tools Used** | AWS Cloud9, Amazon S3, AWS Glue, Amazon Athena, Python (pandas), AWS CLI |

---

## Project Overview

This capstone builds an end-to-end serverless data lake pipeline on AWS to analyze global fisheries data from the Sea Around Us (SAU) dataset. The pipeline ingests raw CSV data, converts it to Parquet format, catalogs it with AWS Glue, and queries it using Amazon Athena SQL.

---

## Architecture

```
CSV Data (SAU Fisheries)
        │
        ▼
  AWS Cloud9 (IDE)
  Python + pandas
  CSV → Parquet conversion
        │
        ▼
  Amazon S3
  data-source-10000 bucket
  (Parquet files)
        │
        ▼
  AWS Glue Crawler (fishcrawler)
  Auto-discovers schema → fishdb
        │
        ▼
  Amazon Athena
  SQL queries on fishdb
        │
        ▼
  query-results-20000 bucket
  (CSV query outputs)
```

---

## Capstone Parts

### Part 1 — Data Ingestion & Storage
**Deliverable:** `EMSE_6586_Capstone_Part1.pdf`

- Configured AWS Cloud9 IDE with VPC and subnet settings
- Created two S3 buckets: `data-source-10000` (input) and `query-results-20000` (output)
- Downloaded 3 SAU fisheries CSV files via AWS CLI:
  - `SAU-GLOBAL-1-v48-0.csv`
  - `SAU-HighSeas-71-v48-0.csv`
  - `SAU-EEZ-242-v48-0.csv`
- Converted CSV files to **Parquet format** using Python and pandas
- Uploaded Parquet files to the S3 data-source bucket

---

### Part 2 — Data Cataloging & Initial Queries
**Deliverable:** `EMSE_6586-Capstone-Part-2-Mimosa.pdf`

- Confirmed all 3 Parquet files in the `data-source-10000` S3 bucket
- Created AWS Glue database: **fishdb**
- Configured AWS Glue crawler: **fishcrawler**
  - Data source: S3 `data-source-10000`
  - IAM role: `CapstoneGlueRole`
  - Target database: `fishdb`
- Ran crawler successfully — auto-generated table schema in Glue Data Catalog
- Configured Amazon Athena query output to `query-results-20000` bucket
- Validated `area_name` column with `SELECT DISTINCT` query
- Queried US dollar value of fish caught by Fiji from Pacific Western Central high seas since 2001
- Created **challenge** view for `ValueAllHighSeasCatch` query

---

### Part 3 — Advanced Queries & Views
**Deliverable:** `EMSE_6586-Capstone-Part-3.pdf`

- Ingested additional EEZ file (`SAU-EEZ-242-v48-0.csv`) — renamed columns to match schema
- Re-ran Glue crawler to update table schema across all 3 data files
- Validated `area_name` now returns 3 distinct values (Fiji, Pacific Western Central, open seas)
- Ran 3 Athena queries analyzing Fiji's fishing catch value since 2001:
  - **ValueOpenSeasCatch** — fish value from open seas by year
  - **ValueEEZCatch** — fish value from Fiji EEZ by year
  - **ValueEEZAndOpenSeasCatch** — combined EEZ + open seas by year
- Created **MackerelsCatch** view showing mackerel catch by year, country, and location
- Queried top mackerel-catching countries by year
- Filtered mackerel catch data for Japan across all years

---

## Key AWS Services Used

| Service | Purpose |
|---|---|
| **AWS Cloud9** | Cloud IDE for Python scripting and AWS CLI commands |
| **Amazon S3** | Object storage for raw Parquet files and query results |
| **AWS Glue** | Schema discovery and Data Catalog (crawler + database) |
| **Amazon Athena** | Serverless SQL queries on S3 data |
| **AWS CLI** | File transfers between Cloud9 and S3 |
| **Python / pandas** | CSV to Parquet conversion |

---

## Dataset

**Source:** [Sea Around Us (SAU) Global Fisheries Data](https://www.seaaroundus.org/)

| File | Description |
|---|---|
| `SAU-GLOBAL-1-v48-0` | Global catch data |
| `SAU-HighSeas-71-v48-0` | High seas catch data |
| `SAU-EEZ-242-v48-0` | Exclusive Economic Zone (Fiji EEZ) catch data |

---

## Repository Structure

```
aws-cloud-capstone-emse6586/
├── EMSE_6586_Capstone_Part1.pdf
├── EMSE_6586-Capstone-Part-2-Mimosa.pdf
├── EMSE_6586-Capstone-Part-3.pdf
└── README.md
```

---

## Acknowledgements

Capstone project completed as part of EMSE 6586 at George Washington University, Spring 2026. Fisheries data sourced from the [Sea Around Us project](https://www.seaaroundus.org/).
