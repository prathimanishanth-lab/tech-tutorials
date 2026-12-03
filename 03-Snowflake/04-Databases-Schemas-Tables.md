# Databases, Schemas, Tables and Views

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Intermediate

## Learning objectives

- Explain the hierarchy of databases, schemas and objects.
- Create and manage permanent, transient and temporary tables.
- Understand standard, secure and materialized views.
- Use fully qualified names and inspect object metadata.
- Apply basic access grants and naming conventions.
- Design RAW, STAGING and MART schemas for a loan analytics pipeline.

## 1. Snowflake object hierarchy

```text
Snowflake Account
  |
  +-- LEARNING_DB (database)
        |
        +-- RAW (schema)
        |     +-- LOANS (table)
        +-- STAGING (schema)
        |     +-- LOAN_CLEAN (view)
        +-- MART (schema)
              +-- LOAN_SUMMARY (view)
```

A **database** is a logical container for schemas. A **schema** organizes tables, views, stages and other objects. A table holds data; a view defines a query over data.

The fully qualified name is `DATABASE.SCHEMA.OBJECT`. This helps avoid ambiguity when working across environments.

## 2. Databases

Create and inspect a database:

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
SHOW DATABASES;
USE DATABASE LEARNING_DB;
SELECT CURRENT_DATABASE();
```

Typical practices:

- Separate development, test and production appropriately.
- Define ownership and access privileges.
- Use consistent names and avoid mixing unrelated workloads.
- Understand that database creation requires appropriate privileges.

## 3. Schemas

Schemas group related objects within a database.

```sql
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.STAGING;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.MART;

SHOW SCHEMAS IN DATABASE LEARNING_DB;
USE SCHEMA LEARNING_DB.RAW;
SELECT CURRENT_SCHEMA();
```

### Common data engineering layers

| Schema | Responsibility | Example objects |
|---|---|---|
| `RAW` | Land source data with minimal changes | `LOANS`, `CUSTOMERS` |
| `STAGING` | Clean, standardize, deduplicate | `LOAN_CLEAN` |
| `MART` | Curated reporting and business metrics | `LOAN_SUMMARY` |

Schema names are conventions, not special Snowflake keywords.

## 4. Tables and common data types

Snowflake supports numeric, string, date/time, Boolean and semi-structured types, among others.

```sql
CREATE TABLE IF NOT EXISTS LEARNING_DB.RAW.LOANS (
    LOAN_ID NUMBER(18,0),
    CUSTOMER_ID NUMBER(18,0),
    AMOUNT NUMBER(12,2),
    STATUS VARCHAR(30),
    UPDATED_AT TIMESTAMP_NTZ
);

INSERT INTO LEARNING_DB.RAW.LOANS
    (LOAN_ID, CUSTOMER_ID, AMOUNT, STATUS, UPDATED_AT)
VALUES
    (1001, 101, 15000.00, 'ACTIVE', CURRENT_TIMESTAMP()),
    (1002, 102, 8200.00, 'CLOSED', CURRENT_TIMESTAMP()),
    (1003, 101, 4600.00, 'ACTIVE', CURRENT_TIMESTAMP());

SELECT * FROM LEARNING_DB.RAW.LOANS;
```

### Table types

| Type | Lifetime and recovery characteristics | Typical use |
|---|---|---|
| Permanent | Persists until dropped; supports Time Travel and Fail-safe according to applicable rules | Production and curated data |
| Transient | Persists until dropped; no Fail-safe | Rebuildable intermediate datasets |
| Temporary | Exists only for the creating session; no Fail-safe | Session-specific working data |

```sql
CREATE TRANSIENT TABLE IF NOT EXISTS LEARNING_DB.STAGING.LOAN_WORK (
    LOAN_ID NUMBER,
    AMOUNT NUMBER(12,2)
);

CREATE TEMPORARY TABLE SESSION_LOANS (
    LOAN_ID NUMBER,
    AMOUNT NUMBER(12,2)
);
```

**Important:** Retention behavior depends on object type, account edition and settings. Transient and temporary objects are not suitable substitutes for permanent data that requires Fail-safe recovery.

## 5. Table constraints and data quality

Snowflake supports constraints, but enforcement differs by table type and constraint. For standard tables, primary key, unique and foreign key constraints are generally informational rather than enforced; `NOT NULL` is enforced.

```sql
CREATE TABLE IF NOT EXISTS LEARNING_DB.RAW.CUSTOMERS (
    CUSTOMER_ID NUMBER NOT NULL,
    CUSTOMER_NAME VARCHAR(100) NOT NULL
);
```

Do not rely on a declared primary key alone to prevent duplicate records in standard tables. Validate uniqueness in ingestion and transformation logic.

## 6. Views

A **standard view** stores a SQL definition rather than a separate copy of query results. The underlying query executes when the view is queried, subject to optimization and caching.

```sql
CREATE OR REPLACE VIEW LEARNING_DB.STAGING.LOAN_CLEAN AS
SELECT LOAN_ID, CUSTOMER_ID, AMOUNT, STATUS
FROM LEARNING_DB.RAW.LOANS
WHERE AMOUNT >= 0;

SELECT * FROM LEARNING_DB.STAGING.LOAN_CLEAN;
```

### Standard vs secure vs materialized views

| View | Key idea | Typical use |
|---|---|---|
| Standard | Saved query definition | Reusable business logic |
| Secure | Designed to limit exposure of underlying definition and certain information | Sensitive data-sharing or governed access patterns |
| Materialized | Stores precomputed results and maintains them | Selected repeated, expensive queries |

Secure views can affect optimization; materialized views incur storage and maintenance costs and have feature restrictions. Choose based on requirements.

```sql
CREATE OR REPLACE SECURE VIEW LEARNING_DB.MART.ACTIVE_LOANS AS
SELECT LOAN_ID, CUSTOMER_ID, AMOUNT
FROM LEARNING_DB.RAW.LOANS
WHERE STATUS = 'ACTIVE';
```

**Note:** A secure view alone is not a complete data security strategy. Configure roles, grants and any masking or row access policies required.

## 7. Building a reporting view

```sql
CREATE OR REPLACE VIEW LEARNING_DB.MART.LOAN_SUMMARY AS
SELECT
    CUSTOMER_ID,
    COUNT(*) AS TOTAL_LOANS,
    SUM(AMOUNT) AS TOTAL_LOAN_AMOUNT
FROM LEARNING_DB.STAGING.LOAN_CLEAN
GROUP BY CUSTOMER_ID;

SELECT * FROM LEARNING_DB.MART.LOAN_SUMMARY
ORDER BY CUSTOMER_ID;
```

This illustrates an ELT flow from raw data through transformation logic to a reporting object.

## 8. CTAS, cloning and object changes

**CTAS (CREATE TABLE AS SELECT)** creates a table from a query result:

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOAN_SNAPSHOT AS
SELECT * FROM LEARNING_DB.MART.LOAN_SUMMARY;
```

**Zero-copy cloning** creates a logical clone that initially shares underlying storage:

```sql
CREATE TABLE LEARNING_DB.RAW.LOANS_COPY
CLONE LEARNING_DB.RAW.LOANS;
```

**ALTER TABLE** changes supported table properties or columns:

```sql
ALTER TABLE LEARNING_DB.RAW.LOANS
ADD COLUMN IF NOT EXISTS SOURCE_SYSTEM VARCHAR(50);
```

Be careful with `CREATE OR REPLACE`: replacing an object can affect existing data, dependencies and grants. Use safe change management in shared environments.

## 9. Inspecting objects and metadata

```sql
SHOW TABLES IN SCHEMA LEARNING_DB.RAW;
SHOW VIEWS IN SCHEMA LEARNING_DB.MART;
DESCRIBE TABLE LEARNING_DB.RAW.LOANS;
DESCRIBE VIEW LEARNING_DB.MART.LOAN_SUMMARY;

SELECT TABLE_NAME, TABLE_TYPE
FROM LEARNING_DB.INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'RAW';
```

`INFORMATION_SCHEMA` helps discover objects and columns. Visibility depends on permissions.

## 10. Roles and access grants

Snowflake uses role-based access control. A reporting role generally needs `USAGE` on the database and schema plus `SELECT` on the relevant view or table.

```sql
-- Illustrative; requires sufficient privileges.
CREATE ROLE IF NOT EXISTS LOAN_REPORT_READER;
GRANT USAGE ON DATABASE LEARNING_DB TO ROLE LOAN_REPORT_READER;
GRANT USAGE ON SCHEMA LEARNING_DB.MART TO ROLE LOAN_REPORT_READER;
GRANT SELECT ON VIEW LEARNING_DB.MART.LOAN_SUMMARY
    TO ROLE LOAN_REPORT_READER;
```

Grant the role to an authorized user or parent role through approved access procedures. Consider future grants for new objects and managed-access schemas for centralized grant administration.

## 11. Object naming and lifecycle practices

- Use meaningful, consistent names (`RAW.LOANS`, `MART.LOAN_SUMMARY`).
- Prefer fully qualified names in deployment scripts.
- Document source-to-target mappings and data ownership.
- Choose permanent, transient and temporary tables intentionally.
- Avoid using temporary tables for data needed across sessions.
- Validate view dependencies before renaming or dropping objects.
- Restrict destructive DDL and review production changes.
- Consider Time Travel retention, recovery needs and storage cost.

## 12. Real-world scenario: loan analytics

```text
SQL Server loan data
       |
       v
ADF / cloud storage
       |
       v
LEARNING_DB.RAW.LOANS
       |
       v
LEARNING_DB.STAGING.LOAN_CLEAN
       |
       v
LEARNING_DB.MART.LOAN_SUMMARY
       |
       v
Power BI
```

**Design considerations:** Incremental loading, source reconciliation, duplicate loan IDs, invalid amounts, customer-level aggregates, access control and reporting refresh performance.

## 13. Common troubleshooting

| Symptom | Likely cause | Next step |
|---|---|---|
| Object does not exist | Wrong database/schema or missing privilege | Check current context and grants |
| Permission denied | Missing `USAGE`, `SELECT` or ownership privilege | Review role and object grants |
| Duplicate business keys | Standard-table PK not enforced | Add data-quality checks and deduplication |
| View query fails | Underlying object changed | Inspect dependencies and view definition |
| Unexpected storage costs | Retained or materialized data | Review object types and retention |
| Temporary table disappears | Session ended | Use transient/permanent table if persistence is required |

## 14. Knowledge check: questions and answers

1. **Database vs schema?** A database contains schemas; a schema organizes objects within a database.
2. **What is a fully qualified object name?** `DATABASE.SCHEMA.OBJECT`.
3. **Permanent vs transient table?** Both persist until dropped, but transient tables do not have Fail-safe.
4. **Temporary vs transient table?** Temporary tables are session-scoped; transient tables persist across sessions.
5. **When use a view?** To reuse SQL logic and present a consistent query interface.
6. **What is a secure view?** A view with additional protection against certain information exposure.
7. **What is a materialized view?** A maintained, stored result for supported query patterns.
8. **Does a standard view store its own data?** Generally no; it stores a query definition.
9. **Are primary keys enforced on standard tables?** Generally no; `NOT NULL` is enforced.
10. **What is CTAS?** Creating a table from a SELECT query result.
11. **What is zero-copy cloning?** Creating a clone that initially shares underlying storage.
12. **Why use separate RAW, STAGING and MART schemas?** To organize ingestion, transformations and reporting.
13. **What grants does a reporting role need?** Typically database/schema `USAGE` and object `SELECT`.
14. **How do you inspect table columns?** `DESCRIBE TABLE` or `INFORMATION_SCHEMA.COLUMNS`.
15. **Why avoid `CREATE OR REPLACE` in production without review?** It can replace objects and affect data or dependencies.

## 15. Hands-on exercises

- [ ] Create `LEARNING_DB` and the `RAW`, `STAGING` and `MART` schemas.
- [ ] Create the `RAW.LOANS` table and insert synthetic records.
- [ ] Create a transient working table and a temporary session table.
- [ ] Create the `STAGING.LOAN_CLEAN` and `MART.LOAN_SUMMARY` views.
- [ ] Inspect tables and views using `SHOW` and `DESCRIBE`.
- [ ] Explain which objects should be permanent and why.
- [ ] Sketch least-privilege access for ETL writers and BI readers.
- [ ] Review all disposable objects before cleaning up your sandbox.

## 16. Key takeaways

- Databases contain schemas; schemas organize tables, views and other objects.
- Table type affects persistence and recovery options.
- Views help separate business logic from physical data storage.
- Standard-table key declarations do not replace data-quality checks.
- Use structured schemas and least-privilege grants for maintainable data pipelines.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
