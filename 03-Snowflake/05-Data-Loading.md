# Data Loading and Stages

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain internal and external stages, file formats, and `COPY INTO`.
- Load CSV, JSON and Parquet data using appropriate mappings.
- Validate incoming files and troubleshoot rejected records.
- Understand file load history, duplicate prevention and idempotent pipelines.
- Compare bulk loading, Snowpipe and Snowpipe Streaming.
- Design a SQL Server to ADLS Gen2 to Snowflake ingestion workflow.

## 1. Data loading architecture

```text
SQL Server / APIs / Applications
              |
       Extract / Export
              |
    Cloud object storage
     (S3 / ADLS / GCS)
              |
        External stage
              |
     COPY INTO or Snowpipe
              |
        RAW Snowflake table
              |
      Validation and ELT
              |
        Curated tables
```

Snowflake supports loading from staged files, continuous file ingestion, and streaming ingestion. Choose based on data volume, latency, file availability and operational requirements.

## 2. What is a stage?

A **stage** is a Snowflake object or location used to access files for loading or unloading. It does not represent a relational table.

| Stage type | Storage location | Common use |
|---|---|---|
| User stage (`@~`) | Snowflake-managed per-user location | Personal test files |
| Table stage (`@%TABLE`) | Snowflake-managed location associated with a table | Table-specific files |
| Named internal stage (`@STAGE`) | Snowflake-managed location | Shared batch ingestion |
| Named external stage (`@STAGE`) | S3, Azure Blob/ADLS or GCS | Cloud data lake ingestion |

**Internal vs external:** Internal stages store files in Snowflake-managed storage; external stages reference cloud object storage managed outside Snowflake. An external stage requires authorized cloud access.

## 3. File formats

A **file format** describes how Snowflake should interpret files. Common types include CSV, JSON, Parquet, Avro and ORC.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;

CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.CSV_FMT
  TYPE = CSV
  SKIP_HEADER = 1
  FIELD_OPTIONALLY_ENCLOSED_BY = '"'
  NULL_IF = ('NULL', '');

CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.JSON_FMT
  TYPE = JSON;

CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.PARQUET_FMT
  TYPE = PARQUET;
```

For CSV, check delimiters, headers, quotes, escape characters, nulls, date formats and character encoding. Incorrect file format settings are a common cause of loading failures.

## 4. End-to-end CSV loading lab

> Run in a sandbox. Requires privileges to create objects and use a warehouse. `PUT` is supported through compatible clients such as SnowSQL or Snowflake CLI, not a standard Snowsight worksheet.

### Step 1: Create a target table

```sql
CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOAN_LOAD_DEMO (
  LOAN_ID NUMBER(18,0),
  AMOUNT NUMBER(12,2)
);
```

### Step 2: Create an internal stage

```sql
CREATE OR REPLACE STAGE LEARNING_DB.RAW.LOAN_STAGE
  FILE_FORMAT = LEARNING_DB.RAW.CSV_FMT;
```

### Step 3: Prepare a local file

Save `loans.csv` locally:

```csv
LOAN_ID,AMOUNT
1001,15000.00
1002,8200.50
1003,4600.00
```

### Step 4: Upload the file

Using a supported command-line client, adapt the absolute path:

```sql
PUT file:///absolute/path/to/loans.csv
  @LEARNING_DB.RAW.LOAN_STAGE
  AUTO_COMPRESS = TRUE;
```

Alternatively, use a supported Snowsight file-upload workflow.

### Step 5: Inspect staged files

```sql
LIST @LEARNING_DB.RAW.LOAN_STAGE;
```

### Step 6: Load and validate

```sql
COPY INTO LEARNING_DB.RAW.LOAN_LOAD_DEMO
FROM @LEARNING_DB.RAW.LOAN_STAGE
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.CSV_FMT)
ON_ERROR = 'ABORT_STATEMENT';

SELECT * FROM LEARNING_DB.RAW.LOAN_LOAD_DEMO
ORDER BY LOAN_ID;

SELECT COUNT(*) AS ROW_COUNT,
       SUM(AMOUNT) AS TOTAL_AMOUNT
FROM LEARNING_DB.RAW.LOAN_LOAD_DEMO;
```

**Expected:** Three rows, with total amount `27800.50`.

## 5. COPY INTO essentials

`COPY INTO <table>` loads staged data into Snowflake tables. Important options include:

| Option | Purpose |
|---|---|
| `FROM` | Stage and optional path |
| `FILE_FORMAT` | Input parsing settings |
| `FILES` / `PATTERN` | Select particular staged files |
| `ON_ERROR` | Define handling for loading errors |
| `VALIDATION_MODE` | Check file data without inserting it |
| `MATCH_BY_COLUMN_NAME` | Match supported input columns by name |
| `FORCE` | Reload eligible files even if load metadata indicates they were loaded |
| `PURGE` | Optionally remove successfully loaded staged files, where supported |

### Column mapping example

When the file column order differs from the table, use a SELECT transformation from the stage:

```sql
-- Example assumes a CSV file with amount in $1 and loan ID in $2.
COPY INTO LEARNING_DB.RAW.LOAN_LOAD_DEMO (LOAN_ID, AMOUNT)
FROM (
  SELECT $2::NUMBER, $1::NUMBER(12,2)
  FROM @LEARNING_DB.RAW.LOAN_STAGE
)
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.CSV_FMT);
```

Use this only with files matching the stated layout. File parsing and mapping options must be compatible with the chosen loading form.

## 6. Error handling and validation

Common `ON_ERROR` strategies include:

- `ABORT_STATEMENT`: Stop the load on an error.
- `CONTINUE`: Load valid rows and report errors for invalid ones, subject to supported behavior.
- `SKIP_FILE`: Skip a file when errors occur; supported variants can apply thresholds.

For a pre-load check:

```sql
COPY INTO LEARNING_DB.RAW.LOAN_LOAD_DEMO
FROM @LEARNING_DB.RAW.LOAN_STAGE
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.CSV_FMT)
VALIDATION_MODE = 'RETURN_ERRORS';
```

Some validation options have restrictions depending on the `COPY` statement form. Also review the `COPY INTO` command output, which includes file-level load status and error information.

### Investigating bad records

1. Confirm stage path and file format.
2. Inspect the staged file name, delimiter, header and quoting.
3. Run a validation-only load when supported.
4. Review the COPY output and load history.
5. Correct the source file or transformation, then retry safely.
6. Reconcile source counts, loaded counts and rejected records.

## 7. Load history and duplicate prevention

Snowflake records file-load metadata for `COPY INTO` and normally avoids reloading files recognized as already loaded within the applicable metadata window. This is **file-level duplicate prevention**, not a guarantee that business records are unique.

```sql
SELECT *
FROM TABLE(
  LEARNING_DB.INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'LEARNING_DB.RAW.LOAN_LOAD_DEMO',
    START_TIME => DATEADD('DAY', -1, CURRENT_TIMESTAMP())
  )
);
```

The table function requires appropriate visibility and has retention/availability limitations. Account-level load history views may have latency.

**Important considerations:**

- Do not rely indefinitely on file-load metadata to prevent duplicates.
- Avoid using `FORCE = TRUE` casually; it can reload files.
- Use stable file naming, batch IDs and business-key deduplication.
- Design retryable pipelines with reconciliation and idempotent `MERGE` logic.

## 8. External stages: Azure Data Lake Storage Gen2

Typical flow:

```text
SQL Server -> Azure Data Factory -> ADLS Gen2
                                   |
                           Snowflake external stage
                                   |
                               COPY INTO
                                   |
                              RAW.LOANS
```

First, an administrator creates and authorizes a Snowflake **storage integration** for the appropriate Azure storage location and grants access to the cloud identity. Then a stage can reference it:

```sql
-- Assumes AZURE_STORAGE_INT is already created and authorized.
CREATE OR REPLACE STAGE LEARNING_DB.RAW.AZURE_LOAN_STAGE
  URL = 'azure://mystorage.blob.core.windows.net/loans'
  STORAGE_INTEGRATION = AZURE_STORAGE_INT
  FILE_FORMAT = LEARNING_DB.RAW.CSV_FMT;

LIST @LEARNING_DB.RAW.AZURE_LOAN_STAGE;

COPY INTO LEARNING_DB.RAW.LOAN_LOAD_DEMO
FROM @LEARNING_DB.RAW.AZURE_LOAN_STAGE
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.CSV_FMT);
```

Use real authorized storage locations, not the placeholder address. Prefer storage integrations to embedding secrets in scripts.

## 9. Loading JSON and Parquet

### JSON into VARIANT

```sql
CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOAN_JSON (
  PAYLOAD VARIANT
);

-- After uploading JSON files to a stage configured for JSON:
-- COPY INTO LEARNING_DB.RAW.LOAN_JSON
-- FROM @LEARNING_DB.RAW.JSON_STAGE
-- FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.JSON_FMT);

-- Example of extracting a nested field:
SELECT PAYLOAD:loan_id::NUMBER AS LOAN_ID
FROM LEARNING_DB.RAW.LOAN_JSON;
```

### Parquet

Parquet is a columnar file format. Snowflake can read Parquet through an appropriate stage/file format, often with column-name matching or explicit field mapping. Confirm source field names and data types before loading.

## 10. Bulk loading vs continuous ingestion

| Method | Typical behavior | Suitable use |
|---|---|---|
| `COPY INTO` | Explicit batch load command using a warehouse | Scheduled bulk files |
| Snowpipe | Managed continuous file ingestion, often event-triggered | Files arriving frequently |
| Snowpipe Streaming | Ingests rows through streaming interfaces without staged files | Low-latency event ingestion |

Snowpipe uses Snowflake-managed ingestion compute; its charging model differs from running a user virtual warehouse for bulk `COPY INTO`.

## 11. Unloading data

`COPY INTO <location>` exports query or table results to files in a stage. This is distinct from `COPY INTO <table>`.

```sql
COPY INTO @LEARNING_DB.RAW.LOAN_STAGE/exports/
FROM (SELECT LOAN_ID, AMOUNT FROM LEARNING_DB.RAW.LOAN_LOAD_DEMO)
FILE_FORMAT = (TYPE = CSV COMPRESSION = GZIP)
HEADER = TRUE;
```

Review access permissions, sensitive data exposure, file retention and export destinations.

## 12. Production pipeline design

For a reliable SQL Server to Snowflake pipeline:

1. Extract incrementally using a persisted watermark or CDC where appropriate.
2. Land files in an organized ADLS folder by source and batch.
3. Record file names, batch IDs, row counts and checksums where useful.
4. Load to raw tables with explicit parsing and error policies.
5. Validate counts, keys, data types and rejected records.
6. Apply deduplication and `MERGE` into curated tables.
7. Advance the successful watermark only after validation.
8. Log status, duration and error details; alert on failures.
9. Enforce least privilege and secure secrets.
10. Monitor ingestion cost, latency and file backlog.

## 13. Troubleshooting guide

| Symptom | Possible cause | What to check |
|---|---|---|
| Stage cannot list files | Cloud permission or path issue | Integration authorization, URL and access |
| Wrong number of columns | CSV delimiter/header mismatch | File format and sample file |
| Numeric conversion error | Invalid source value | Validation output and source data |
| Zero rows loaded | Empty/wrong path or file already loaded | `LIST`, COPY output and load history |
| Duplicate business rows | Repeated source records or forced reload | Batch IDs, keys and deduplication |
| Slow loads | Too few/oversized files, warehouse sizing or concurrency | File sizes, parallelism and query history |
| Missing recent data | Pipeline failure or ingestion delay | Orchestration logs, pipe status and load history |

## 14. Knowledge check: questions and answers

1. **Internal vs external stage?** Internal stores files in Snowflake-managed storage; external references cloud object storage.
2. **What is a file format?** Parsing rules for input/output files.
3. **What does `COPY INTO <table>` do?** Loads staged files into a table.
4. **How does Snowflake avoid reloading the same file?** It uses file-load metadata within applicable limits.
5. **Does file-load tracking guarantee unique loan IDs?** No; business-key deduplication is separate.
6. **How do you investigate rejected records?** Review COPY output, validation results, source files and history.
7. **What is `ON_ERROR`?** A setting controlling how load errors are handled.
8. **What is `VALIDATION_MODE`?** A way to inspect load errors without inserting data, when supported.
9. **What does `LIST @stage` do?** Shows files accessible at a stage path.
10. **What is a storage integration?** A Snowflake object enabling controlled access to external cloud storage.
11. **When use Snowpipe?** When staged files arrive continuously and automated ingestion is useful.
12. **When use bulk COPY?** For scheduled or explicit batch loading.
13. **What is Snowpipe Streaming?** A row-oriented streaming ingestion option without staged files.
14. **How do you support retries?** Track batches and apply idempotent load/merge logic.
15. **What is unloading?** Exporting data to files with `COPY INTO <location>`.

## 15. Hands-on exercises

- [ ] Create a CSV file with three loan rows.
- [ ] Create a file format, internal stage and target table.
- [ ] Upload the file using a supported client or UI.
- [ ] Run `LIST`, validate the file and execute `COPY INTO`.
- [ ] Compare source and target counts and totals.
- [ ] Re-run COPY and observe file-load tracking behavior.
- [ ] Create a deliberately invalid CSV row and inspect the error.
- [ ] Sketch an ADLS Gen2 external stage integration.
- [ ] Describe an idempotent incremental ingestion strategy.

## 16. Key takeaways

- Stages provide access to files; file formats define how to interpret them.
- `COPY INTO` is the core explicit bulk-loading command.
- Validate errors and reconcile loaded data rather than assuming success.
- File-level load tracking does not replace business-key deduplication.
- Use authorized external integrations, monitoring and safe retry patterns.
- Select bulk COPY, Snowpipe or Snowpipe Streaming based on latency and workload needs.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

*Technical learning notes with synthetic examples. Use a sandbox and never publish confidential data, passwords or connection strings.*
