# Azure Data Factory and Snowflake Integration

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain how Azure Data Factory (ADF), SQL Server, Azure Data Lake Storage Gen2 (ADLS), Snowflake and Power BI work together.
- Design full and incremental extraction pipelines with persisted watermarks.
- Configure the logical components of linked services, datasets, stages and storage integrations.
- Load staged files using `COPY INTO`, transform data with SQL and publish curated marts.
- Implement validation, safe retries, audit logging, security and monitoring.
- Compare ADF-orchestrated loading with Snowpipe-based ingestion.

## 1. Reference architecture

```text
SQL Server (source)
      |
      v
ADF Copy Activity / Self-hosted IR if needed
      |
      v
ADLS Gen2 landing zone (batch folders)
      |
      v
Snowflake external stage + COPY INTO
      |
      v
RAW.LOANS -> STAGING.LOAN_LATEST -> MART.LOANS_CURRENT
      |                                      |
      +---- Audit, quality and alerts -------+
                                             |
                                             v
                                           Power BI
```

ADF coordinates movement and workflow execution. Snowflake provides managed storage, SQL transformation and compute. Power BI consumes approved reporting data.

## 2. Roles of each service

| Component | Main responsibility |
|---|---|
| SQL Server | Transactional source and change timestamps or CDC |
| ADF | Pipeline scheduling, extraction, orchestration and retries |
| Integration Runtime | Connectivity and execution environment for ADF activities |
| ADLS Gen2 | Durable landing of source files |
| Snowflake stage | Authorized reference to files in ADLS |
| Snowflake RAW | Preserve ingested source data and audit fields |
| Snowflake STAGING/MART | Deduplication, transformations and curated outputs |
| Power BI | Reporting on governed data |

## 3. Prerequisites

- An Azure subscription with ADF and an ADLS Gen2 storage account.
- An accessible SQL Server source and suitable read permissions.
- A Snowflake account with database, schema, warehouse and role permissions.
- ADF linked services for SQL Server and ADLS; a Snowflake linked service if using connector activities.
- Authorized network paths and a suitable Integration Runtime.
- A storage integration allowing Snowflake to read the designated ADLS container.
- Nonproduction test data, secret management and cost controls.

**Connectivity:** On-premises or private SQL Server sources commonly require a self-hosted Integration Runtime or another supported network arrangement. Do not assume the default Azure runtime can reach a private server.

## 4. ADF linked services, datasets and activities

- **Linked service:** Connection and authentication information for a system.
- **Dataset:** Data structure or location referenced by an activity.
- **Pipeline:** Logical workflow containing activities.
- **Trigger:** Starts a pipeline on a schedule or supported event.
- **Copy activity:** Moves data between supported sources and sinks.
- **Lookup:** Retrieves a watermark or control value.
- **Stored procedure / script activity:** Executes supported SQL operations.
- **If Condition / ForEach:** Adds conditional and iterative orchestration.

A common sequence is `Lookup watermark -> Copy changed rows -> Snowflake load -> Validate -> Update watermark -> Notify`.

## 5. Full load vs incremental load

| Full load | Incremental load |
|---|---|
| Extracts all required rows | Extracts changes since a saved position |
| Simple initial implementation | Reduces repeated transfer and processing |
| Useful for small reference tables or initial loads | Useful for large transactional tables |
| Can be expensive at scale | Requires watermark/CDC, retries and delete handling |

For a loan table, an incremental approach might use `ModifiedDate` and a persisted successful watermark. Timestamp-only extraction does not automatically detect hard deletes.

## 6. Watermark pattern

Maintain a control table containing the last successfully committed extraction boundary. Use a fixed upper bound for each batch.

```sql
-- SQL Server illustration; create in an authorized control database.
CREATE TABLE dbo.ETL_Watermark (
    PipelineName varchar(100) PRIMARY KEY,
    LastSuccessTime datetime2(3) NOT NULL
);

-- Illustrative source query with a half-open interval:
SELECT LoanID, CustomerID, LoanAmount, ModifiedDate
FROM dbo.Loans
WHERE ModifiedDate >= @LastSuccessTime
  AND ModifiedDate < @BatchUpperBound;
```

Using an inclusive lower bound can deliberately re-read boundary records. Deduplicate or upsert downstream. Use a stable upper bound and consistent timezone conventions. For tied timestamps or late-arriving changes, consider source sequence IDs, CDC or an overlap window.

**Critical rule:** Advance the saved watermark only after the destination load, validation and downstream processing succeed.

## 7. ADLS landing design

Use immutable, uniquely named files and batch-specific folders:

```text
landing/loans/
  load_date=2026-12-03/
    batch_id=20261203T100000Z/
      loans_part_001.parquet
      loans_part_002.parquet
```

Record batch ID, source row count, extraction boundaries and file paths. Prefer Parquet when supported and suitable for typed analytical extracts; CSV remains useful for simple interchange but needs careful parsing.

## 8. Snowflake database and raw table

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.STAGING;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.MART;

CREATE TABLE IF NOT EXISTS LEARNING_DB.RAW.LOANS (
    LOAN_ID NUMBER,
    CUSTOMER_ID NUMBER,
    LOAN_AMOUNT NUMBER(12,2),
    MODIFIED_DATE TIMESTAMP_NTZ,
    BATCH_ID VARCHAR(100),
    SOURCE_FILE VARCHAR(500),
    LOADED_AT TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP()
);
```

## 9. Azure storage integration and external stage

An administrator must first create and authorize a Snowflake storage integration for the intended Azure container, including required Azure consent and storage permissions. The example below assumes `AZURE_STORAGE_INT` already exists.

```sql
CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.LOAN_PARQUET_FMT
  TYPE = PARQUET;

CREATE OR REPLACE STAGE LEARNING_DB.RAW.AZURE_LOAN_STAGE
  URL = 'azure://exampleaccount.blob.core.windows.net/landing/loans/'
  STORAGE_INTEGRATION = AZURE_STORAGE_INT
  FILE_FORMAT = LEARNING_DB.RAW.LOAN_PARQUET_FMT;

LIST @LEARNING_DB.RAW.AZURE_LOAN_STAGE;
```

Replace the example URL with an authorized storage location. The external stage points to ADLS files; it does not copy them into Snowflake by itself.

## 10. Load files with COPY INTO

For Parquet files with the named fields shown below, a transformation can map source fields and capture file metadata:

```sql
-- Illustrative; use a specific batch path in production.
COPY INTO LEARNING_DB.RAW.LOANS
  (LOAN_ID, CUSTOMER_ID, LOAN_AMOUNT, MODIFIED_DATE,
   BATCH_ID, SOURCE_FILE)
FROM (
  SELECT
    $1:LoanID::NUMBER,
    $1:CustomerID::NUMBER,
    $1:LoanAmount::NUMBER(12,2),
    $1:ModifiedDate::TIMESTAMP_NTZ,
    'BATCH_001',
    METADATA$FILENAME
  FROM @LEARNING_DB.RAW.AZURE_LOAN_STAGE
)
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.LOAN_PARQUET_FMT)
ON_ERROR = 'ABORT_STATEMENT';
```

Use the actual Parquet field names and a unique batch ID. Verify the file layout, COPY transformation support and output before production use. Keep the staged file set scoped to the intended batch.

## 11. Deduplicate and MERGE into curated tables

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOANS_CURRENT (
    LOAN_ID NUMBER,
    CUSTOMER_ID NUMBER,
    LOAN_AMOUNT NUMBER(12,2),
    MODIFIED_DATE TIMESTAMP_NTZ
);

MERGE INTO LEARNING_DB.MART.LOANS_CURRENT tgt
USING (
  SELECT LOAN_ID, CUSTOMER_ID, LOAN_AMOUNT, MODIFIED_DATE
  FROM LEARNING_DB.RAW.LOANS
  WHERE BATCH_ID = 'BATCH_001'
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID
    ORDER BY MODIFIED_DATE DESC, LOADED_AT DESC, SOURCE_FILE DESC
  ) = 1
) src
ON tgt.LOAN_ID = src.LOAN_ID
WHEN MATCHED AND src.MODIFIED_DATE >= tgt.MODIFIED_DATE THEN
  UPDATE SET
    CUSTOMER_ID = src.CUSTOMER_ID,
    LOAN_AMOUNT = src.LOAN_AMOUNT,
    MODIFIED_DATE = src.MODIFIED_DATE
WHEN NOT MATCHED THEN
  INSERT (LOAN_ID, CUSTOMER_ID, LOAN_AMOUNT, MODIFIED_DATE)
  VALUES (src.LOAN_ID, src.CUSTOMER_ID, src.LOAN_AMOUNT, src.MODIFIED_DATE);
```

For production, use a deterministic source change sequence where available. Timestamps and file names alone may not establish correct event order. Implement delete handling separately if the source supports deletes.

## 12. ADF orchestration sequence

1. **Lookup:** Read the last successful watermark.
2. **Set batch boundary:** Capture a consistent upper timestamp or CDC position.
3. **Copy:** Extract the source changes into a unique ADLS batch folder.
4. **Load:** Invoke the Snowflake load through a supported connector, SQL activity or orchestrated procedure.
5. **Transform:** Execute validated SQL or a stored procedure in Snowflake.
6. **Reconcile:** Compare source and target counts, totals and duplicate keys.
7. **Commit control state:** Update watermark only after successful processing.
8. **Audit:** Record batch status, timings and file counts.
9. **Alert:** Notify operations on failure or SLA breach.

ADF activity availability and connector configuration vary. Choose supported authentication and execution mechanisms for your environment.

## 13. Audit logging and reconciliation

Useful audit fields:

| Field | Purpose |
|---|---|
| `BATCH_ID` | Unique execution identifier |
| `START_TIME` / `END_TIME` | Processing duration |
| `LOW_WATERMARK` / `HIGH_WATERMARK` | Extracted source interval |
| `SOURCE_COUNT` | Rows read from source |
| `LOADED_COUNT` | Rows loaded into raw storage |
| `REJECTED_COUNT` | Failed records |
| `STATUS` | Started, succeeded or failed |
| `ERROR_MESSAGE` | Troubleshooting context |

Validate not only counts but also business keys, nulls, financial totals and source-to-target consistency.

## 14. Safe retries and idempotency

A pipeline may fail after files are copied but before the watermark is updated. A safe retry should not create duplicate business rows.

Recommended approach:

- Use unique batch IDs and immutable landing files.
- Keep the same logical source interval on retry.
- Track loaded files and batch status.
- Deduplicate and `MERGE` by business key.
- Update watermark only after end-to-end validation.
- Avoid indiscriminate `COPY FORCE = TRUE` or destructive truncation.
- Document recovery from partial loads and downstream failures.

## 15. Security and authentication

- Use ADF managed identities and Azure RBAC where supported.
- Store credentials in Azure Key Vault or another approved secret manager.
- Use a Snowflake storage integration for ADLS access.
- Grant least-privilege Snowflake roles for loading and transformation.
- Restrict private SQL Server connectivity and consider private endpoints where supported.
- Separate DEV, UAT and PROD identities, storage and warehouses.
- Do not store passwords, tokens or production connection strings in GitHub.

## 16. COPY orchestration vs Snowpipe

| ADF + COPY INTO | Snowpipe |
|---|---|
| Explicitly orchestrated batch loads | Managed continuous file ingestion |
| Useful for controlled scheduled extracts | Useful for frequent file arrivals |
| User warehouse compute for COPY | Managed ingestion compute |
| ADF can control batch completion and validation | Downstream orchestration still needed for validation and transformations |

Both patterns can be valid. Avoid running competing loaders over the same file paths without a clear ownership and deduplication design.

## 17. Monitoring and troubleshooting

| Symptom | Possible cause | Investigation |
|---|---|---|
| SQL Server extraction fails | Network, credentials or source query | ADF activity logs and Integration Runtime |
| ADLS files missing | Incorrect dataset/path or failed Copy | ADF output and storage path |
| Snowflake stage cannot list files | Integration permissions or URL mismatch | Storage integration and `LIST @stage` |
| COPY rejects rows | Format or type mismatch | COPY output and validation |
| Duplicate loans | Retry, overlapping watermark or duplicate source events | Batch IDs and MERGE source uniqueness |
| Watermark advances too early | Control update before downstream success | Pipeline dependency and audit state |
| Power BI shows stale data | Failed pipeline or reporting refresh | End-to-end freshness timestamps |
| High compute cost | Oversized warehouse or inefficient transformations | Warehouse metering and Query Profile |

## 18. Real-world loan reporting scenario

A finance analytics platform extracts approved loan transactions from SQL Server every hour. ADF lands changed records in ADLS, Snowflake loads them to RAW, applies deduplication and upserts current loan state, and Power BI reports on curated data.

**Success measures:** Timely availability, correct totals, no duplicate loan IDs, traceable batches, safe recovery and controlled access.

## 19. Knowledge check: questions and answers

1. **What does ADF do?** Orchestrates movement, activities, scheduling and operational workflow.
2. **What does ADLS do?** Stores landed source files for ingestion and replay.
3. **What is a Snowflake external stage?** A reference to files in authorized cloud storage.
4. **Where do transformations run?** Often in Snowflake SQL, with ADF orchestrating execution.
5. **What is a watermark?** A persisted position used to identify incremental changes.
6. **Why use a fixed upper boundary?** To define a repeatable extraction interval.
7. **How do you handle retries?** Stable batches, deduplication, MERGE and delayed watermark advancement.
8. **How do you detect deletes?** Use CDC, tombstones or reconciliation as appropriate.
9. **What is a storage integration?** A controlled authorization mechanism for external cloud storage.
10. **How do you secure ADLS access?** Managed identities, least privilege and authorized integrations.
11. **Why store raw files?** For traceability, validation and replay.
12. **How do you validate a load?** Counts, keys, totals, rejected rows and freshness.
13. **COPY INTO vs Snowpipe?** Explicit batch loading versus managed continuous file ingestion.
14. **What is an Integration Runtime?** ADF's connectivity and activity execution infrastructure.
15. **How do you monitor the pipeline?** ADF runs, Snowflake history, audit tables and alerts.

## 20. Hands-on exercises

- [ ] Draw the SQL Server -> ADF -> ADLS -> Snowflake -> Power BI architecture.
- [ ] Create RAW, STAGING and MART schemas in a sandbox.
- [ ] Design an incremental extraction query with two watermark boundaries.
- [ ] Define an ADLS folder naming convention with batch IDs.
- [ ] Configure a sample external stage with an authorized integration.
- [ ] Test a COPY command on synthetic files.
- [ ] Deduplicate and MERGE source changes into a current-state table.
- [ ] Design an audit table and failure alert.
- [ ] Explain a safe retry after a partially completed load.

## 21. Key takeaways

- ADF orchestrates; ADLS lands files; Snowflake loads and transforms data.
- Incremental pipelines need consistent boundaries and persisted successful watermarks.
- Batch IDs, validation and idempotent MERGE logic enable safe retries.
- Storage integrations and managed identities support secure access.
- Monitor the full workflow, not just the COPY command.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
- [Microsoft Learn: Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction)

[Back to tutorial index](README.md)
 
