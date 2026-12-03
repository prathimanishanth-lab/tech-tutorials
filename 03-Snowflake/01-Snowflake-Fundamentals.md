# Snowflake Fundamentals

**Series:** Snowflake Technical Learning Notes | Tutorial 01  
**Level:** Beginner to Intermediate  
**Focus:** Cloud data platforms, SQL, ETL/ELT, data warehousing and analytics

## Learning objectives

By the end of this tutorial, you should be able to:

- Explain what Snowflake is and why it is cloud-native.
- Describe its storage, compute and cloud services layers.
- Create and query basic database objects.
- Understand virtual warehouses and their cost implications.
- Describe common ingestion and transformation patterns.
- Connect Snowflake concepts to SQL Server and SSIS experience.

## 1. What is Snowflake?

**Snowflake** is a managed cloud data platform used for analytics, data engineering, data warehousing and other data workloads. It runs on infrastructure from **AWS, Microsoft Azure and Google Cloud**.

Unlike SQL Server installed on a virtual machine, Snowflake manages the underlying platform infrastructure. Users still configure access, compute, pipelines, governance and cost controls.

### Key capabilities

- Managed, cloud-native infrastructure
- Separation of storage and compute
- SQL querying and transformations
- Structured and semi-structured data support
- Elastic compute with virtual warehouses
- Data sharing, cloning and historical data access
- Integration with cloud storage, orchestration and BI tools

## 2. Cloud-native vs cloud-hosted

| Cloud-hosted | Cloud-native |
|---|---|
| Traditional application deployed on cloud infrastructure | Designed to take advantage of cloud infrastructure |
| Example: SQL Server on an Azure VM | Example: Snowflake on Azure |
| Customer typically manages OS and database installation | Snowflake manages underlying database platform operations |
| Scaling can require infrastructure changes | Storage and virtual warehouse compute scale separately |

**Key takeaway:** Cloud-native means *built for the cloud, not merely moved to the cloud*.

## 3. Snowflake architecture

Snowflake has three conceptual layers:

1. **Database storage:** Snowflake-managed storage for table data, organized internally for efficient analytics.
2. **Compute:** Virtual warehouses that execute queries and data processing workloads.
3. **Cloud services:** Authentication, metadata, query optimization, transaction coordination and other platform services.

```text
                  Snowflake Cloud Services
                  (metadata, access, planning)
                              |
             +----------------+----------------+
             |                                 |
       ETL Warehouse                    BI Warehouse
       (transformations)                (reporting)
             |                                 |
             +----------------+----------------+
                              |
                    Snowflake-managed
                       Table Storage
```

Separate warehouses can access shared tables without requiring duplicate copies of the data.

## 4. Core Snowflake objects

| Object | Purpose |
|---|---|
| Organization / Account | Administrative and service boundaries |
| Database | Logical container for schemas |
| Schema | Organizes tables, views and other objects |
| Table | Stores data |
| View | Saved query definition |
| Virtual warehouse | Compute for SQL and supported workloads |
| Stage | Location reference for loading or unloading files |
| File format | Describes CSV, JSON, Parquet and other file formats |
| Role | Group of privileges used for access control |

A common naming structure is `DATABASE.SCHEMA.OBJECT`.

## 5. First SQL exercise

> Use a personal sandbox with permission to create objects. Object creation and warehouse usage may incur costs.

```sql
-- Create a learning database and schema
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;

-- Create a sample table
CREATE OR REPLACE TABLE LEARNING_DB.RAW.CUSTOMERS (
    CUSTOMER_ID NUMBER,
    CUSTOMER_NAME VARCHAR(100),
    COUNTRY VARCHAR(50),
    UPDATED_AT TIMESTAMP_NTZ
);

-- Insert synthetic data
INSERT INTO LEARNING_DB.RAW.CUSTOMERS
    (CUSTOMER_ID, CUSTOMER_NAME, COUNTRY, UPDATED_AT)
VALUES
    (101, 'Ava', 'Australia', CURRENT_TIMESTAMP()),
    (102, 'Noah', 'New Zealand', CURRENT_TIMESTAMP()),
    (103, 'Mia', 'Australia', CURRENT_TIMESTAMP());

-- Query the data
SELECT COUNTRY, COUNT(*) AS CUSTOMER_COUNT
FROM LEARNING_DB.RAW.CUSTOMERS
GROUP BY COUNTRY
ORDER BY CUSTOMER_COUNT DESC;
```

**Expected result:** Australia has 2 customers; New Zealand has 1.

## 6. Virtual warehouses

A virtual warehouse supplies compute resources for running queries and transformations. It can be resized, suspended and resumed independently of table storage.

```sql
-- Requires suitable warehouse privileges
CREATE WAREHOUSE IF NOT EXISTS LEARNING_WH
    WAREHOUSE_SIZE = 'XSMALL'
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE;

USE WAREHOUSE LEARNING_WH;
SELECT CURRENT_WAREHOUSE();
```

- **Scale up:** Increase warehouse size for heavier processing.
- **Scale out:** Use multi-cluster warehouse capability for higher concurrency, where supported/configured.
- **Auto-suspend:** Stop idle compute after a configured period.
- **Auto-resume:** Restart compute when a query requires it.

**Cost note:** Warehouse compute usage is billed separately from storage, and some Snowflake services have their own charges. Avoid leaving learning warehouses running unnecessarily.

## 7. Data loading basics

Snowflake commonly loads files from internal or external stages. Cloud object storage such as Amazon S3, Azure Data Lake Storage and Google Cloud Storage can be used as external sources.

```text
SQL Server / API / application
              |
       Extract or export
              |
        Cloud storage
              |
       External stage
              |
          COPY INTO
              |
       Snowflake RAW table
              |
      SQL transformations
              |
        Curated tables
              |
           Power BI
```

A simple internal-stage example:

```sql
CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.CSV_FMT
    TYPE = CSV
    SKIP_HEADER = 1;

CREATE OR REPLACE STAGE LEARNING_DB.RAW.CUSTOMER_STAGE
    FILE_FORMAT = LEARNING_DB.RAW.CSV_FMT;

-- After uploading a compatible CSV file to the stage:
-- COPY INTO LEARNING_DB.RAW.CUSTOMERS
-- FROM @LEARNING_DB.RAW.CUSTOMER_STAGE;
```

The `COPY INTO` example is commented out because it requires a staged file with compatible columns and types. Snowpipe supports managed continuous file ingestion; Snowpipe Streaming supports a different ingestion path for streaming rows.

## 8. ETL vs ELT

| ETL | ELT |
|---|---|
| Extract, Transform, Load | Extract, Load, Transform |
| Transform before loading to the target warehouse | Load raw data first, then transform in the target platform |
| Often associated with traditional SSIS workflows | Common in Snowflake-centric analytics architectures |

Both approaches can be used with Snowflake. Choose based on data quality, governance, latency, cost and system requirements.

### SQL transformation example

```sql
CREATE OR REPLACE VIEW LEARNING_DB.RAW.CUSTOMER_COUNTS AS
SELECT COUNTRY, COUNT(*) AS CUSTOMER_COUNT
FROM LEARNING_DB.RAW.CUSTOMERS
GROUP BY COUNTRY;

SELECT * FROM LEARNING_DB.RAW.CUSTOMER_COUNTS;
```

## 9. Important platform features

| Feature | Basic meaning |
|---|---|
| Micro-partitions | Snowflake-managed storage units that support pruning |
| Query Profile | Tool for investigating query execution and bottlenecks |
| Time Travel | Access to historical data within configured retention |
| Fail-safe | Separate recovery mechanism for eligible permanent objects; not direct user self-service |
| Zero-copy cloning | Creates a logical clone that initially shares underlying storage |
| Streams | Expose change records for incremental processing |
| Tasks | Schedule or trigger SQL/procedure execution |
| VARIANT | Data type for semi-structured values such as JSON |
| RBAC | Role-based access control for privileges |

These topics are expanded in later tutorials.

## 10. Snowflake compared with SQL Server and SSIS

| Traditional stack | Snowflake ecosystem |
|---|---|
| SQL Server data warehouse | Snowflake database, schemas and tables |
| SQL Server compute | Snowflake virtual warehouses |
| SSIS packages | ADF or other orchestration with Snowflake SQL transformations |
| SQL Server Agent | Snowflake Tasks or external orchestration |
| SQL Server execution plans | Snowflake Query Profile |
| SQL Server permissions | Snowflake roles and grants |
| Power BI on SQL Server | Power BI connected to Snowflake |

These are conceptual mappings, not exact one-to-one replacements.

## 11. Practical architecture scenario

A financial analytics team needs to report on loan transactions stored in SQL Server.

1. Extract approved source data through Azure Data Factory.
2. Land files in Azure Data Lake Storage Gen2.
3. Load files into Snowflake raw tables through a stage and `COPY INTO`.
4. Transform and validate the data using Snowflake SQL.
5. Publish curated tables or views for Power BI.
6. Monitor pipeline failures, query performance, access and cost.

**Design considerations:** Incremental watermarks, duplicate handling, late-arriving data, access permissions, environment separation and reconciliation totals.

## 12. Knowledge check

1. **What makes Snowflake cloud-native?** Managed cloud architecture, elastic compute and cloud ecosystem integration.
2. **What are its three architectural layers?** Storage, compute and cloud services.
3. **What is a virtual warehouse?** Compute resources for executing supported workloads.
4. **Can two warehouses access the same table?** Yes, subject to access privileges.
5. **What happens when a warehouse is suspended?** Its compute stops; stored data remains available.
6. **What is a stage?** A reference to a location used for file ingestion or unloading.
7. **What does `COPY INTO` do?** Loads files into tables when configured for loading.
8. **What is ELT?** Extract, Load, Transform.
9. **What is Time Travel?** Historical data access within the configured retention window.
10. **Who manages permissions and costs?** The customer configures access and usage controls within the managed platform.

## 13. Hands-on practice checklist

- [ ] Create a sandbox database and schema.
- [ ] Create a sample customer table.
- [ ] Insert synthetic records and run aggregate queries.
- [ ] Create and query a view.
- [ ] Identify the current warehouse and inspect auto-suspend settings.
- [ ] Sketch a SQL Server -> Azure Data Factory -> Snowflake -> Power BI flow.
- [ ] Explain one benefit and one cost consideration of separating storage and compute.

## 14. Key takeaways

- Snowflake is a managed cloud data platform, not a database installed on your own VM.
- Its storage, compute and cloud services layers serve different purposes.
- Virtual warehouses enable workload isolation and elastic processing.
- Stages, `COPY INTO`, SQL transformations and orchestration tools support data pipelines.
- Sound data engineering still requires security, validation, monitoring and cost management.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

---

*Technical learning material with synthetic examples. Do not upload confidential employer code, credentials, connection strings or production data to public repositories.*
