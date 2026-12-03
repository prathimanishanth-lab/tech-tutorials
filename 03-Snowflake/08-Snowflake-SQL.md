# Snowflake SQL for Data Engineers

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Write reliable SQL using CTEs, joins, aggregations, and window functions.
- Use `QUALIFY` and `ROW_NUMBER()` for deterministic deduplication.
- Apply `MERGE` for incremental upserts and explain its limitations.
- Handle NULLs, dates, timestamps, and semi-structured JSON.
- Design Slowly Changing Dimension (SCD) Type 2 logic.
- Validate transformations, troubleshoot errors, and consider performance.

## 1. Set up a practice environment

> Run these examples only in a sandbox using synthetic data. Object creation and compute may incur charges.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.STAGING;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.MART;

CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOAN_UPDATES (
  EVENT_ID NUMBER,
  LOAN_ID NUMBER,
  CUSTOMER_ID NUMBER,
  AMOUNT NUMBER(12,2),
  STATUS VARCHAR(20),
  MODIFIED_AT TIMESTAMP_NTZ
);

INSERT INTO LEARNING_DB.RAW.LOAN_UPDATES VALUES
 (1,1001,101,15000,'ACTIVE','2026-01-01 09:00:00'),
 (2,1001,101,14500,'ACTIVE','2026-01-02 09:00:00'),
 (3,1002,102,8200,'ACTIVE','2026-01-01 10:00:00'),
 (4,1002,102,0,'CLOSED','2026-01-03 12:00:00'),
 (5,1003,103,NULL,'PENDING','2026-01-02 15:00:00');
```

`EVENT_ID` acts as a deterministic tie-breaker for this synthetic example.

## 2. SELECT, WHERE, GROUP BY and HAVING

```sql
SELECT STATUS, COUNT(*) AS EVENT_COUNT,
       SUM(AMOUNT) AS TOTAL_AMOUNT
FROM LEARNING_DB.RAW.LOAN_UPDATES
WHERE MODIFIED_AT >= '2026-01-01'::TIMESTAMP_NTZ
GROUP BY STATUS
HAVING COUNT(*) >= 1
ORDER BY EVENT_COUNT DESC;
```

- `WHERE` filters rows before grouping.
- `GROUP BY` forms groups.
- `HAVING` filters aggregated groups.
- `ORDER BY` sorts the result.

## 3. Common Table Expressions (CTEs)

CTEs improve readability by naming intermediate query logic.

```sql
WITH latest_events AS (
  SELECT *
  FROM LEARNING_DB.RAW.LOAN_UPDATES
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID
    ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
  ) = 1
)
SELECT STATUS, COUNT(*) AS LOAN_COUNT
FROM latest_events
GROUP BY STATUS;
```

A CTE is a query construct, not automatically a materialized table. For repeated expensive transformations, benchmark a staged table or other appropriate approach.

## 4. Window functions

Window functions calculate values across related rows without collapsing them into a single row per group.

```sql
SELECT
  LOAN_ID, EVENT_ID, MODIFIED_AT,
  ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
  ) AS RN,
  LAG(AMOUNT) OVER (
    PARTITION BY LOAN_ID ORDER BY MODIFIED_AT, EVENT_ID
  ) AS PREVIOUS_AMOUNT
FROM LEARNING_DB.RAW.LOAN_UPDATES;
```

| Function | Purpose |
|---|---|
| `ROW_NUMBER()` | Unique sequence per partition |
| `RANK()` | Rank with gaps for ties |
| `DENSE_RANK()` | Rank without gaps for ties |
| `LAG()` / `LEAD()` | Previous/next row values |
| `SUM() OVER (...)` | Running or partitioned totals |

## 5. QUALIFY and deduplication

`QUALIFY` filters results of window functions, much like `HAVING` filters aggregates.

```sql
SELECT LOAN_ID, CUSTOMER_ID, AMOUNT, STATUS, MODIFIED_AT
FROM LEARNING_DB.RAW.LOAN_UPDATES
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY LOAN_ID
  ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
) = 1;
```

**Why not order by amount?** The highest loan amount is not necessarily the latest event. Use business-defined event time and a deterministic tie-breaker.

### Persist a deduplicated staging table

```sql
CREATE OR REPLACE TABLE LEARNING_DB.STAGING.LOAN_LATEST AS
SELECT EVENT_ID, LOAN_ID, CUSTOMER_ID, AMOUNT, STATUS, MODIFIED_AT
FROM LEARNING_DB.RAW.LOAN_UPDATES
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY LOAN_ID
  ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
) = 1;
```

## 6. MERGE for incremental upserts

`MERGE` conditionally updates or inserts rows based on a match predicate.

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOANS_CURRENT (
  LOAN_ID NUMBER,
  CUSTOMER_ID NUMBER,
  AMOUNT NUMBER(12,2),
  STATUS VARCHAR(20),
  MODIFIED_AT TIMESTAMP_NTZ
);

MERGE INTO LEARNING_DB.MART.LOANS_CURRENT AS tgt
USING LEARNING_DB.STAGING.LOAN_LATEST AS src
ON tgt.LOAN_ID = src.LOAN_ID
WHEN MATCHED AND src.MODIFIED_AT >= tgt.MODIFIED_AT THEN
  UPDATE SET
    tgt.CUSTOMER_ID = src.CUSTOMER_ID,
    tgt.AMOUNT = src.AMOUNT,
    tgt.STATUS = src.STATUS,
    tgt.MODIFIED_AT = src.MODIFIED_AT
WHEN NOT MATCHED THEN
  INSERT (LOAN_ID, CUSTOMER_ID, AMOUNT, STATUS, MODIFIED_AT)
  VALUES (src.LOAN_ID, src.CUSTOMER_ID, src.AMOUNT,
          src.STATUS, src.MODIFIED_AT);
```

**INSERT vs MERGE:** `INSERT` adds rows; `MERGE` can conditionally insert, update, or delete based on source-target matching. Deduplicate the source first: multiple source rows matching one target can cause nondeterministic or failed updates. A standard Snowflake table's declared primary key generally does not enforce uniqueness.

### Idempotency

A pipeline is idempotent when safely retrying the same logical batch does not change the intended final result. Use stable business keys, batch identifiers, deterministic ordering, and appropriate update conditions.

## 7. NULL handling

SQL NULL means unknown or absent; `= NULL` does not test for nullness.

```sql
SELECT
  LOAN_ID,
  AMOUNT,
  COALESCE(AMOUNT, 0) AS AMOUNT_DEFAULTED,
  IFF(AMOUNT IS NULL, 'MISSING', 'PRESENT') AS AMOUNT_STATUS
FROM LEARNING_DB.RAW.LOAN_UPDATES;
```

Useful functions:

- `IS NULL` / `IS NOT NULL`: null tests.
- `COALESCE(a,b)`: first non-NULL value.
- `NULLIF(a,b)`: NULL if equal.
- `TRY_TO_NUMBER(...)`: NULL instead of an error for invalid conversion.
- `IS DISTINCT FROM`: null-safe comparison.

**Data-quality caution:** Replacing missing loan amounts with zero may change business meaning. Preserve missingness unless the requirement explicitly calls for a default.

## 8. Joins and reconciliation

```sql
SELECT r.LOAN_ID, r.AMOUNT AS RAW_AMOUNT,
       m.AMOUNT AS MART_AMOUNT
FROM LEARNING_DB.STAGING.LOAN_LATEST r
LEFT JOIN LEARNING_DB.MART.LOANS_CURRENT m
  ON r.LOAN_ID = m.LOAN_ID
WHERE m.LOAN_ID IS NULL
   OR r.AMOUNT IS DISTINCT FROM m.AMOUNT;
```

Use this to identify missing or mismatched records. For full reconciliation, check counts, sums, duplicate keys, and unexpected target-only rows.

## 9. Date and timestamp operations

```sql
SELECT
  LOAN_ID,
  MODIFIED_AT,
  DATE_TRUNC('DAY', MODIFIED_AT) AS MODIFIED_DAY,
  DATEADD('DAY', 7, MODIFIED_AT) AS PLUS_SEVEN_DAYS,
  DATEDIFF('DAY', MODIFIED_AT, CURRENT_TIMESTAMP()) AS DAYS_AGO
FROM LEARNING_DB.RAW.LOAN_UPDATES;
```

Snowflake supports timestamp types including `TIMESTAMP_NTZ`, `TIMESTAMP_LTZ`, and `TIMESTAMP_TZ`. Define timezone conventions explicitly in pipelines, particularly when combining systems.

## 10. Semi-structured data: VARIANT and FLATTEN

```sql
WITH events AS (
  SELECT PARSE_JSON('{"loan_id":1001,"customer":{"id":101},"tags":["new","online"]}') AS PAYLOAD
)
SELECT
  PAYLOAD:loan_id::NUMBER AS LOAN_ID,
  PAYLOAD:customer.id::NUMBER AS CUSTOMER_ID,
  f.VALUE::STRING AS TAG
FROM events,
LATERAL FLATTEN(INPUT => PAYLOAD:tags) f;
```

- `VARIANT` holds semi-structured values.
- `PARSE_JSON` converts a JSON string to VARIANT.
- Path expressions such as `PAYLOAD:customer.id` access nested fields.
- `LATERAL FLATTEN` expands arrays or objects into rows.

## 11. Slowly Changing Dimension Type 2 (SCD2)

SCD Type 2 preserves historical versions when tracked attributes change.

Typical columns:

| Column | Purpose |
|---|---|
| `CUSTOMER_SK` | Surrogate key for each version |
| `CUSTOMER_ID` | Business key |
| `CUSTOMER_NAME` | Tracked attribute |
| `VALID_FROM` | Version start timestamp |
| `VALID_TO` | Version end timestamp, exclusive |
| `IS_CURRENT` | Current version flag |

### Example dimension

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.DIM_CUSTOMER (
  CUSTOMER_SK NUMBER IDENTITY,
  CUSTOMER_ID NUMBER,
  CUSTOMER_NAME VARCHAR(100),
  VALID_FROM TIMESTAMP_NTZ,
  VALID_TO TIMESTAMP_NTZ,
  IS_CURRENT BOOLEAN
);

INSERT INTO LEARNING_DB.MART.DIM_CUSTOMER
  (CUSTOMER_ID, CUSTOMER_NAME, VALID_FROM, VALID_TO, IS_CURRENT)
VALUES (101, 'Ava Smith', '2026-01-01 00:00:00', NULL, TRUE);
```

### Two-step change processing

For a changed customer name, expire the old version and insert a new one. Run both steps in one transaction:

```sql
BEGIN;

UPDATE LEARNING_DB.MART.DIM_CUSTOMER
SET VALID_TO = '2026-02-01 00:00:00'::TIMESTAMP_NTZ,
    IS_CURRENT = FALSE
WHERE CUSTOMER_ID = 101 AND IS_CURRENT = TRUE
  AND CUSTOMER_NAME IS DISTINCT FROM 'Ava Jones';

INSERT INTO LEARNING_DB.MART.DIM_CUSTOMER
  (CUSTOMER_ID, CUSTOMER_NAME, VALID_FROM, VALID_TO, IS_CURRENT)
SELECT 101, 'Ava Jones', '2026-02-01 00:00:00'::TIMESTAMP_NTZ,
       NULL, TRUE
WHERE NOT EXISTS (
  SELECT 1 FROM LEARNING_DB.MART.DIM_CUSTOMER
  WHERE CUSTOMER_ID = 101 AND IS_CURRENT = TRUE
    AND CUSTOMER_NAME = 'Ava Jones'
);

COMMIT;
```

This is a single-record teaching example, **not a complete production SCD2 loader**. Production logic should compare all tracked attributes, use stable source-effective timestamps, deduplicate input, handle late arrivals and deletes, ensure exactly one current version per key, and prevent overlapping validity ranges. A single conventional `MERGE` does not automatically implement both expiration and insertion of a new history row.

### SCD2 validation

```sql
SELECT CUSTOMER_ID, COUNT(*) AS CURRENT_VERSIONS
FROM LEARNING_DB.MART.DIM_CUSTOMER
WHERE IS_CURRENT = TRUE
GROUP BY CUSTOMER_ID
HAVING COUNT(*) > 1;
```

Expected: no rows.

## 12. SQL Server and Snowflake differences

| SQL Server concept | Snowflake note |
|---|---|
| `TOP (n)` | `LIMIT n` or `FETCH` |
| `ISNULL()` | `COALESCE()` / `IFNULL()` |
| `GETDATE()` | `CURRENT_TIMESTAMP()` |
| CTE and window functions | Supported; Snowflake also has `QUALIFY` |
| SQL Server Agent jobs | Snowflake Tasks or external orchestration |
| Index tuning | Micro-partition pruning, clustering and Query Profile |

Always verify type conversions and timestamp semantics during migrations.

## 13. Performance and cost practices

1. Avoid `SELECT *` when only a few columns are needed.
2. Filter early and examine micro-partition pruning.
3. Deduplicate before joining or merging.
4. Review Query Profile for scans, joins and spills.
5. Use appropriate warehouse size and auto-suspend.
6. Measure both execution time and credits consumed.
7. Avoid repeatedly materializing unnecessary intermediate tables.

## 14. Troubleshooting

| Symptom | Likely issue | Next step |
|---|---|---|
| Duplicate rows after MERGE | Multiple source matches or nonunique business keys | Deduplicate source and validate target |
| Latest row is wrong | Ordering uses amount or tied timestamps | Use event time and stable tie-breaker |
| NULL amounts become zero | Overuse of `COALESCE` | Confirm business semantics |
| Timestamp mismatch | Mixed timezone conventions | Normalize timestamp types and timezones |
| SCD2 overlaps | Non-atomic updates or late events | Validate ranges and transactional logic |
| Slow transformation | Large scans or inefficient joins | Query Profile and pruning review |

## 15. Real-world scenario: loan update pipeline

```text
SQL Server -> ADF -> ADLS -> Snowflake RAW.LOAN_UPDATES
                                  |
                                  v
                         QUALIFY + ROW_NUMBER
                                  |
                                  v
                          STAGING.LOAN_LATEST
                                  |
                                  v
                              MERGE INTO
                                  |
                                  v
                           MART.LOANS_CURRENT
                                  |
                                  v
                                Power BI
```

**Checks:** Source-to-target counts, unique loan IDs, latest event ordering, missing values, stale updates, retries, and reporting totals.

## 16. Knowledge check: questions and answers

1. **What is a CTE?** A named query expression used within a statement.
2. **What does `QUALIFY` do?** Filters results based on window functions.
3. **Why use `ROW_NUMBER()`?** To assign one ordered row per partition for deduplication.
4. **Why add a tie-breaker?** To make latest-row selection deterministic.
5. **MERGE vs INSERT?** MERGE conditionally updates/inserts/deletes; INSERT adds rows.
6. **What causes nondeterministic MERGE behavior?** Multiple source rows matching the same target row.
7. **How do you check for NULL?** `IS NULL`, not `= NULL`.
8. **What is `COALESCE`?** Returns the first non-NULL expression.
9. **What is `VARIANT`?** A type for semi-structured data.
10. **What does `FLATTEN` do?** Expands arrays or objects into rows.
11. **What is SCD Type 2?** Maintaining historical dimension versions over time.
12. **How is SCD2 different from Type 1?** Type 1 overwrites attributes; Type 2 preserves history.
13. **How do you validate SCD2?** Check one current row per key and nonoverlapping periods.
14. **How do you make incremental loads retry-safe?** Stable keys, deterministic ordering, transactions and reconciliation.
15. **How do you investigate slow SQL?** Query Profile, pruning, joins, spills and warehouse usage.

## 17. Hands-on exercises

- [ ] Run the synthetic setup SQL.
- [ ] Deduplicate loans using `QUALIFY` and a deterministic order.
- [ ] Compare `ROW_NUMBER`, `RANK`, and `DENSE_RANK` on tied values.
- [ ] Create a staging table and merge it into the current-state target.
- [ ] Rerun the MERGE and confirm the intended result is unchanged.
- [ ] Identify missing amounts without silently converting them to zero.
- [ ] Extract nested fields from JSON and expand an array.
- [ ] Apply an SCD2 customer-name change and validate current rows.
- [ ] Review Query Profile for one aggregation or MERGE.

## 18. Key takeaways

- CTEs and window functions make transformation logic clearer.
- `QUALIFY` is especially useful for latest-record selection.
- Deterministic deduplication is essential before incremental `MERGE`.
- NULL and timestamp handling must preserve business meaning.
- SCD2 requires historical versioning, not merely an upsert.
- Validate correctness, retry behavior, performance and cost together.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)

---

*Technical learning notes with synthetic examples. Run only in a sandbox and never publish confidential data or credentials.*
