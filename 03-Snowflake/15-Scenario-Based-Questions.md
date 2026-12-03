# Snowflake Scenario-Based Questions and Practical Solutions

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Intermediate to Advanced

## Learning objectives

- Design realistic Snowflake data engineering solutions.
- Explain technical decisions, tradeoffs, failure handling and validation.
- Apply SQL Server, SSIS, ADF and Power BI knowledge to cloud architectures.
- Practice migration, CDC, SCD2, performance, security, cost and recovery scenarios.

## A practical problem-solving framework

For each scenario, document:

1. **Requirements:** Source, volume, latency, availability and governance.
2. **Architecture:** Components, data flow and responsibilities.
3. **Implementation:** SQL, pipeline activities and security configuration.
4. **Tradeoffs:** Cost, complexity, performance and recoverability.
5. **Validation:** Counts, totals, keys, freshness, tests and monitoring.
6. **Recovery:** Retries, backfills, rollback and incident response.

## 1. Migrate a SQL Server data warehouse to Snowflake

**Situation:** An existing SQL Server warehouse uses SSIS packages, stored procedures and Power BI.

**Approach:**

- Inventory databases, schemas, tables, procedures, SSIS dependencies and reporting queries.
- Assess data types, SQL dialect differences, workload peaks and SLAs.
- Design Snowflake RAW, STAGING and MART schemas and separate ETL/BI warehouses.
- Extract historical data into ADLS Gen2 and load using stages and `COPY INTO`.
- Rewrite incompatible SQL and move appropriate transformations into Snowflake.
- Implement incremental synchronization and a parallel-run period.
- Compare counts, financial totals, keys, report results and query latency before cutover.

**Tradeoff:** A direct lift-and-shift of SSIS logic may work initially, but cloud ELT can simplify maintenance and scaling. Preserve controls during migration.

## 2. Design an incremental loan pipeline

**Situation:** Millions of loan rows exist in SQL Server; only changed records should be processed hourly.

**Approach:** Store a successful watermark or CDC position. Capture a fixed batch upper bound, extract the interval through ADF, land immutable files in ADLS, load to Snowflake RAW, deduplicate and MERGE into MART. Advance the watermark only after validation.

```sql
-- SQL Server extraction concept:
-- WHERE ModifiedDate >= @LastSuccessTime
--   AND ModifiedDate < @BatchUpperBound
```

**Validation:** Source versus loaded row counts, duplicate loan IDs, balances, late changes and freshness.

## 3. Prevent duplicate records during retries

**Situation:** ADF fails after Snowflake loads files but before the pipeline marks success.

**Approach:**

- Assign a stable batch ID and track file names.
- Keep the same logical source interval on retry.
- Use Snowflake file-load history as one control, not the only control.
- Deduplicate source rows by business key and deterministic event order.
- Apply an idempotent `MERGE` rather than blind repeated inserts.

```sql
SELECT *
FROM LEARNING_DB.RAW.LOAN_UPDATES
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY LOAN_ID
  ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
) = 1;
```

**Tradeoff:** Timestamp-only ordering is insufficient when events can tie or arrive out of order; use a source sequence where available.

## 4. Implement change data capture using Streams and Tasks

**Situation:** New and updated loan records must flow from RAW into curated reporting tables.

**Approach:** Create a standard stream on the source table, use a scheduled or triggered task, consume changes through transactional DML, and monitor task history and stream staleness.

```sql
CREATE STREAM IF NOT EXISTS LEARNING_DB.RAW.LOANS_STREAM
ON TABLE LEARNING_DB.RAW.LOANS;

SELECT METADATA$ACTION, METADATA$ISUPDATE, *
FROM LEARNING_DB.RAW.LOANS_STREAM;
```

**Important:** A stream exposes change records and an offset. A plain SELECT does not consume it. Standard streams can represent updates as delete/insert pairs. Define explicit delete handling.

## 5. Implement SCD Type 2 for customer details

**Situation:** Customer names or classifications change, but reporting must preserve historical values.

**Approach:**

1. Use a customer business key and a surrogate key per version.
2. Track `VALID_FROM`, `VALID_TO` and `IS_CURRENT`.
3. Compare all tracked attributes.
4. Expire the old current row and insert a new version transactionally.
5. Handle late-arriving events and prevent overlapping validity periods.

```sql
SELECT CUSTOMER_ID, COUNT(*) AS CURRENT_COUNT
FROM LEARNING_DB.MART.DIM_CUSTOMER
WHERE IS_CURRENT = TRUE
GROUP BY CUSTOMER_ID
HAVING COUNT(*) > 1;
```

**Validation:** No duplicate current versions, no overlapping periods, and correct point-in-time reporting.

## 6. Troubleshoot a slow Power BI report

**Situation:** A dashboard query takes 40 seconds.

**Approach:** Find the query in Query History, inspect Query Profile, compare queue and execution time, examine partitions scanned, joins and spilling, then benchmark SQL rewrites or warehouse changes.

```sql
SELECT QUERY_ID, WAREHOUSE_NAME, TOTAL_ELAPSED_TIME,
       EXECUTION_TIME, QUEUED_OVERLOAD_TIME, BYTES_SCANNED
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
ORDER BY START_TIME DESC
LIMIT 20;
```

**Tradeoff:** A larger warehouse can help resource-heavy queries, but poor pruning or join explosion may require SQL/model changes. Measure both latency and credits.

## 7. Reduce Snowflake compute costs

**Situation:** BI warehouses remain active while dashboards are idle, and analysts share the same compute.

**Approach:** Analyze warehouse metering, enable sensible auto-suspend, isolate ad hoc queries, right-size BI compute and evaluate multi-cluster only when concurrency justifies it.

```sql
SHOW WAREHOUSES;
-- Example sandbox setting:
ALTER WAREHOUSE REPORTING_WH SET AUTO_SUSPEND = 60;
```

**Validation:** Credits per day, idle runtime, p95 dashboard latency, queue time and ETL completion SLAs. Resource monitors do not cap all serverless and storage charges.

## 8. Recover an accidentally updated table

**Situation:** An ETL process sets loan amounts to zero.

**Approach:** Stop the faulty pipeline, identify the last correct statement or timestamp, query historical data using Time Travel, create a point-in-time clone, reconcile it and restore through a controlled change.

```sql
-- Replace with a real query ID within the retention window.
SELECT * FROM LEARNING_DB.RAW.LOANS
AT (STATEMENT => '<QUERY_ID>');
```

**Tradeoff:** Time Travel is limited by retention. Fail-safe is a separate last-resort mechanism, not a self-service query option.

## 9. Protect sensitive customer information

**Situation:** ETL services require detailed raw data, but Power BI users should see only approved information.

**Approach:** Separate ETL and reporting roles, restrict RAW schemas, expose curated views, apply masking and row access policies where needed, secure service identities and audit access.

```sql
GRANT USAGE ON DATABASE LEARNING_DB TO ROLE REPORT_READER;
GRANT USAGE ON SCHEMA LEARNING_DB.MART TO ROLE REPORT_READER;
GRANT SELECT ON ALL VIEWS IN SCHEMA LEARNING_DB.MART
TO ROLE REPORT_READER;
```

**Validation:** Test as the actual BI role and confirm sensitive values and unauthorized rows are inaccessible.

## 10. Handle failed Snowpipe ingestion

**Situation:** New files arrive in ADLS, but the target table stops updating.

**Approach:** Confirm files exist, inspect stage permissions, event notification integration, pipe status and copy history; resolve malformed files or cloud permissions, then requeue eligible files or perform a controlled backfill.

```sql
SELECT SYSTEM$PIPE_STATUS('LEARNING_DB.RAW.LOAN_PIPE');
SHOW PIPES IN SCHEMA LEARNING_DB.RAW;
```

**Tradeoff:** Pipe refresh has documented scope and age limitations. Use bulk COPY for suitable older backfills and reconcile to avoid duplicates.

## 11. Process semi-structured loan application JSON

**Situation:** API payloads contain nested customer details and document arrays.

**Approach:** Retain original JSON in a VARIANT column, extract typed fields into curated tables and use `LATERAL FLATTEN` for document arrays.

```sql
WITH src AS (
 SELECT PARSE_JSON('{"customer":{"id":101},"tags":["new","online"]}') AS V
)
SELECT V:customer.id::NUMBER AS CUSTOMER_ID,
       F.VALUE::STRING AS TAG
FROM src, LATERAL FLATTEN(INPUT => V:tags) F;
```

**Validation:** Required fields, malformed JSON, missing arrays, parent-child counts and schema drift.

## 12. Choose between COPY INTO, Snowpipe and Snowpipe Streaming

| Requirement | Suitable starting point |
|---|---|
| Scheduled nightly files | Bulk `COPY INTO` |
| Frequent new files in cloud storage | Snowpipe |
| Low-latency event rows without staged files | Snowpipe Streaming |

**Decision factors:** Source format, latency, throughput, operational monitoring, error recovery and total cost.

## 13. Handle late-arriving and deleted source records

**Situation:** A loan update arrives after a newer update; some loans are deleted upstream.

**Approach:** Use source event time plus a stable sequence/CDC position, reject stale updates to current-state targets, and process delete events explicitly. Timestamp-based extraction alone does not detect hard deletes.

**Validation:** Current-state row counts, delete reconciliation and event ordering.

## 14. Diagnose warehouse queuing

**Situation:** Reports are fast individually but slow during peak business hours.

**Approach:** Compare `QUEUED_OVERLOAD_TIME` with execution time, inspect concurrent workloads, isolate BI from ETL and evaluate multi-cluster scaling. Increasing one cluster's size is not always the best concurrency fix.

## 15. Design a reliable production release

**Situation:** A SQL transformation change must be promoted safely.

**Approach:** Version SQL in Git, use pull requests, validate changes in a nonproduction Snowflake environment, run reconciliation tests, deploy through approved controls, monitor results and maintain a recovery plan. Avoid embedding credentials or confidential data in public repositories.

## 16. Common troubleshooting checklist

| Symptom | Investigate | Evidence |
|---|---|---|
| Missing data | Pipeline, stage, COPY history, watermark | File list and audit logs |
| Duplicate rows | Source keys, retries, MERGE input | Duplicate-key query |
| Slow SQL | Scans, pruning, joins, spills | Query Profile |
| High cost | Warehouse runtime, serverless features, storage | Metering history |
| Access denied | Active role, grants, network policies | `SHOW GRANTS`, login history |
| Stale reports | Load completion, transformation task, BI refresh | End-to-end timestamps |
| Recovery failure | Retention, permissions, wrong point in time | Historical query and clone validation |

## 17. Practical review questions with answer guidance

1. **How would you migrate SQL Server to Snowflake?** Inventory dependencies, design target layers, load history, migrate transformations, validate and cut over.
2. **How do you prevent duplicates on retries?** Stable batches, deterministic deduplication and idempotent MERGE.
3. **How do you troubleshoot slow queries?** Query History, Query Profile, pruning, joins, spills, queues and measured changes.
4. **How do you implement SCD2?** Expire changed versions and insert new versions transactionally, preserving history.
5. **How do you control cost?** Right-size warehouses, auto-suspend, isolate workloads and monitor all charge categories.
6. **How do you secure raw customer data?** Least-privilege roles, curated views, policies and audited service identities.
7. **How do you recover an accidental update?** Time Travel, validated clone and controlled restoration within retention.
8. **How do you manage CDC?** Supported source CDC or streams, transactional consumption and explicit delete handling.
9. **How do you investigate missing Snowpipe files?** Stage, notifications, pipe status, load history and controlled backfill.
10. **How do you validate an end-to-end pipeline?** Counts, totals, keys, freshness, errors, audit state and retry behavior.

## 18. Hands-on exercises

- [ ] Draw the SQL Server -> ADF -> ADLS -> Snowflake -> Power BI migration architecture.
- [ ] Build a synthetic incremental loan extract with a fixed watermark interval.
- [ ] Deduplicate source changes and MERGE into a current-state table.
- [ ] Design an SCD2 dimension and validate one current row per business key.
- [ ] Investigate a slow query using Query Profile.
- [ ] Prepare a warehouse cost baseline and optimization plan.
- [ ] Design least-privilege access for ETL and BI roles.
- [ ] Demonstrate point-in-time cloning for recovery in a sandbox.
- [ ] Sketch monitoring and alerting for a Snowpipe pipeline.

## 19. Key takeaways

- Good data engineering designs begin with requirements and measurable success criteria.
- Migration, ingestion, transformation and reporting require end-to-end validation.
- Idempotency, change ordering and delete handling are essential for incremental pipelines.
- Performance, security and cost are design constraints, not afterthoughts.
- Reliable recovery depends on retention, monitoring and rehearsed procedures.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
- [Microsoft Learn: Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction)

[Back to tutorial index](README.md)
