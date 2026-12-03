# Streams and Tasks

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Understand how streams expose changes and track an offset.
- Distinguish standard, append-only, and insert-only streams.
- Interpret stream metadata and transaction semantics.
- Create scheduled and triggered tasks, including task graphs.
- Implement incremental `MERGE` processing safely.
- Monitor task history, stream staleness, failures, and costs.

## 1. What are streams and tasks?

A **stream** is a Snowflake change-tracking object that records an offset for a supported source object. Querying a stream exposes changes between its offset and the current table version. It does not maintain a separate permanent copy of every changed row.

A **task** executes SQL or a stored procedure on a schedule or when a supported trigger condition is met.

```text
Source files -> RAW.LOANS -> LOANS_STREAM -> MERGE task -> MART.LOANS_CURRENT
                    |                           |
                 Changes                  Task history
```

Together they support incremental ELT pipelines, but a stream is not the same as SQL Server's transaction-log CDC.

## 2. Stream types

| Type | Behavior | Typical use |
|---|---|---|
| Standard | Tracks inserts and deletes, including update representation | General CDC-style processing |
| Append-only | Tracks inserted rows, not deletes/updates | Insert-heavy tables |
| Insert-only | Tracks inserts on supported external/other objects | Supported external ingestion scenarios |

Choose based on the source object and whether updates and deletes matter. Stream support varies by source object type.

## 3. Stream metadata columns

Standard streams expose columns including:

- `METADATA$ACTION`: `INSERT` or `DELETE`.
- `METADATA$ISUPDATE`: Indicates whether the record is part of an update representation.
- `METADATA$ROW_ID`: Snowflake-generated row identifier for change tracking.

An update can appear as a delete of the old row and insert of the new row. Do not assume the stream contains one simple `UPDATE` event per business record.

## 4. Create a sample source table and stream

> Run only in a sandbox with suitable privileges and an active warehouse.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.MART;

CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOANS (
  LOAN_ID NUMBER NOT NULL,
  CUSTOMER_ID NUMBER,
  AMOUNT NUMBER(12,2),
  UPDATED_AT TIMESTAMP_NTZ
);

INSERT INTO LEARNING_DB.RAW.LOANS VALUES
  (1001, 101, 15000.00, CURRENT_TIMESTAMP()),
  (1002, 102, 8200.00, CURRENT_TIMESTAMP());

CREATE OR REPLACE STREAM LEARNING_DB.RAW.LOANS_STREAM
  ON TABLE LEARNING_DB.RAW.LOANS;
```

The stream starts tracking changes from its creation offset. The initial existing rows above are not automatically a backlog of new changes.

```sql
INSERT INTO LEARNING_DB.RAW.LOANS
VALUES (1003, 103, 4600.00, CURRENT_TIMESTAMP());

SELECT LOAN_ID, AMOUNT, METADATA$ACTION,
       METADATA$ISUPDATE, METADATA$ROW_ID
FROM LEARNING_DB.RAW.LOANS_STREAM;
```

## 5. Reading vs consuming a stream

A normal `SELECT` from a stream **does not advance its offset**. The offset advances when the stream is used by a committed DML transaction that consumes its changes.

- A successful consuming transaction advances the stream offset.
- A failed or rolled-back transaction does not consume the changes.
- Multiple consumers should generally use separate streams on the same source.
- Stream data represents changes between offsets, not an indefinitely retained event log.

## 6. Build a current-state target table

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOANS_CURRENT (
  LOAN_ID NUMBER NOT NULL,
  CUSTOMER_ID NUMBER,
  AMOUNT NUMBER(12,2),
  UPDATED_AT TIMESTAMP_NTZ
);

-- Seed existing rows once, before consuming later stream changes.
INSERT INTO LEARNING_DB.MART.LOANS_CURRENT
SELECT * FROM LEARNING_DB.RAW.LOANS
WHERE LOAN_ID IN (1001, 1002);
```

For a real pipeline, establish a consistent initial snapshot and stream offset to avoid gaps or double counting.

## 7. Incremental MERGE using a stream

For a simple insert/update demonstration, consume the stream's inserted images and use `MERGE` by business key. This example **does not propagate source deletes**; a complete CDC design must explicitly handle them.

```sql
MERGE INTO LEARNING_DB.MART.LOANS_CURRENT AS tgt
USING (
  SELECT LOAN_ID, CUSTOMER_ID, AMOUNT, UPDATED_AT
  FROM LEARNING_DB.RAW.LOANS_STREAM
  WHERE METADATA$ACTION = 'INSERT'
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID
    ORDER BY UPDATED_AT DESC
  ) = 1
) AS src
ON tgt.LOAN_ID = src.LOAN_ID
WHEN MATCHED THEN UPDATE SET
  tgt.CUSTOMER_ID = src.CUSTOMER_ID,
  tgt.AMOUNT = src.AMOUNT,
  tgt.UPDATED_AT = src.UPDATED_AT
WHEN NOT MATCHED THEN INSERT
  (LOAN_ID, CUSTOMER_ID, AMOUNT, UPDATED_AT)
VALUES (src.LOAN_ID, src.CUSTOMER_ID, src.AMOUNT, src.UPDATED_AT);
```

**Important:** In production, use deterministic event ordering (for example, source sequence plus timestamp), enforce or validate business-key uniqueness, and decide how to handle deletes and out-of-order events. `ROW_NUMBER()` by timestamp alone is not sufficient if timestamps tie.

## 8. What is a task?

A task runs SQL statements or calls supported procedures. Tasks may use a user-managed warehouse or serverless task compute, depending on configuration.

### Scheduled task

```sql
-- Assumes ETL_WH exists and the stream/target are configured.
CREATE OR REPLACE TASK LEARNING_DB.RAW.LOAN_REFRESH_TASK
  WAREHOUSE = ETL_WH
  SCHEDULE = '5 MINUTES'
  WHEN SYSTEM$STREAM_HAS_DATA('LEARNING_DB.RAW.LOANS_STREAM')
AS
MERGE INTO LEARNING_DB.MART.LOANS_CURRENT AS tgt
USING (
  SELECT LOAN_ID, CUSTOMER_ID, AMOUNT, UPDATED_AT
  FROM LEARNING_DB.RAW.LOANS_STREAM
  WHERE METADATA$ACTION = 'INSERT'
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID ORDER BY UPDATED_AT DESC
  ) = 1
) AS src
ON tgt.LOAN_ID = src.LOAN_ID
WHEN MATCHED THEN UPDATE SET
  CUSTOMER_ID = src.CUSTOMER_ID,
  AMOUNT = src.AMOUNT,
  UPDATED_AT = src.UPDATED_AT
WHEN NOT MATCHED THEN INSERT
  (LOAN_ID, CUSTOMER_ID, AMOUNT, UPDATED_AT)
VALUES (src.LOAN_ID, src.CUSTOMER_ID, src.AMOUNT, src.UPDATED_AT);

ALTER TASK LEARNING_DB.RAW.LOAN_REFRESH_TASK RESUME;
```

Newly created tasks are generally suspended until resumed. Review required privileges, warehouse access, and task ownership.

### Triggered task

Triggered tasks can run when a supported stream has changes, without a fixed schedule. Supported syntax and behavior depend on the task type and Snowflake configuration. Consult current documentation before replacing a scheduled design.

## 9. Task graphs

Tasks can form a dependency graph:

```text
ROOT_TASK: Load RAW
       |
       v
VALIDATE_TASK: Check data quality
       |
       v
MERGE_TASK: Update MART
       |
       v
AUDIT_TASK: Record completion
```

Child tasks can be defined with `AFTER <predecessor_task>`. Design for retry behavior, failure handling, graph ownership, and avoiding overlapping runs.

## 10. Stream staleness

Streams depend on retained change-tracking history. If the source changes and the stream offset falls outside the available retention window, the stream can become **stale**, preventing reliable consumption.

```sql
SHOW STREAMS IN SCHEMA LEARNING_DB.RAW;

SELECT SYSTEM$STREAM_HAS_DATA('LEARNING_DB.RAW.LOANS_STREAM');
```

Monitor `STALE_AFTER` and related stream metadata through `SHOW STREAMS` or supported views. Consume active streams regularly and investigate prolonged task failures promptly.

`SYSTEM$STREAM_HAS_DATA` is a trigger-oriented signal and can produce false positives; it is not an exact row-count function.

## 11. Monitoring task execution

```sql
SHOW TASKS IN SCHEMA LEARNING_DB.RAW;

SELECT *
FROM TABLE(
  LEARNING_DB.INFORMATION_SCHEMA.TASK_HISTORY(
    SCHEDULED_TIME_RANGE_START => DATEADD('DAY', -1, CURRENT_TIMESTAMP())
  )
)
ORDER BY SCHEDULED_TIME DESC;
```

Review task state, duration, error messages, warehouse usage, and downstream row counts. History availability and privileges vary by interface.

## 12. Failure handling and idempotency

A reliable incremental pipeline should:

1. Use stable business keys and deterministic change ordering.
2. Consume stream data and update the target in one committed transaction.
3. Handle source deletes where required.
4. Avoid multiple tasks consuming the same stream unintentionally.
5. Monitor staleness, task failures, and freshness.
6. Reconcile source and target counts and amounts.
7. Plan for schema changes and historical backfills.

A failed transaction generally leaves the stream offset unchanged, enabling retry, but external side effects and multi-step workflows still need careful design.

## 13. Cost and performance considerations

- Streams are change-tracking objects; retention and source-table change tracking can have storage implications.
- User-managed tasks use warehouse compute; serverless tasks have a separate managed compute billing model.
- Avoid running frequent empty scheduled tasks without a business need.
- Use `WHEN SYSTEM$STREAM_HAS_DATA(...)` appropriately, while recognizing false positives.
- Keep MERGE source data deduplicated and monitor target scan cost.

## 14. Real-world loan analytics scenario

```text
SQL Server -> ADF -> ADLS -> Snowpipe -> RAW.LOANS
                                         |
                                         v
                                    LOANS_STREAM
                                         |
                                         v
                                    MERGE TASK
                                         |
                                         v
                                  MART.LOANS_CURRENT
                                         |
                                         v
                                       Power BI
```

**Operational checkpoints:** Data arrival, stream offset, task completion, duplicate loan IDs, late changes, deletes, reconciliation, and reporting freshness.

## 15. Troubleshooting guide

| Symptom | Possible cause | What to check |
|---|---|---|
| Stream shows no rows | No changes after offset or already consumed | Source DML, stream offset, task history |
| Task does not run | Suspended, privileges, schedule or trigger | `SHOW TASKS`, task history, ownership |
| Task fails on MERGE | Duplicate source keys or schema mismatch | Source uniqueness, target columns, error message |
| Stream becomes stale | Changes not consumed within retention | `STALE_AFTER`, failures, retention policy |
| Reporting misses deletes | MERGE handles only inserts/updates | Standard-stream delete records and target delete logic |
| Repeated or missing rows | Initial snapshot/offset mismatch or retries | Watermarks, transaction boundaries, reconciliation |

## 16. Knowledge check: questions and answers

1. **What does a stream track?** An offset that exposes changes to a supported source object.
2. **Does a SELECT consume a stream?** No, not by itself.
3. **What advances the offset?** A committed DML transaction consuming the stream.
4. **How are updates represented?** Often as delete and insert change records in standard streams.
5. **What is an append-only stream?** A stream focused on inserted records.
6. **What is a task?** A scheduled or triggered SQL/procedure execution object.
7. **How do you activate a task?** `ALTER TASK ... RESUME`.
8. **How can tasks run conditionally?** With a supported `WHEN` condition such as `SYSTEM$STREAM_HAS_DATA`.
9. **What is stream staleness?** Loss of access to changes needed by an old stream offset.
10. **How do you monitor tasks?** Task history, task metadata, error messages and downstream checks.
11. **Why use MERGE?** To apply insert/update changes by business key.
12. **How do you avoid duplicate target rows?** Deduplicate source changes and use deterministic keys and logic.
13. **How do you process deletes?** Interpret standard-stream delete records and apply appropriate target deletes.
14. **What is a task graph?** A dependency chain of tasks.
15. **How do retries work?** Failed transactions do not commit target changes or advance consumed stream offsets.

## 17. Hands-on exercises

- [ ] Create a source table and standard stream.
- [ ] Insert a new loan and inspect metadata columns.
- [ ] Confirm a SELECT does not consume the stream.
- [ ] Run a MERGE and confirm the stream offset advances.
- [ ] Update and delete source rows; inspect standard-stream behavior.
- [ ] Create a scheduled task in a sandbox and resume it.
- [ ] Inspect task history and then suspend the task.
- [ ] Design a delete-aware, retry-safe MERGE workflow.
- [ ] Document how you would detect stream staleness.

## 18. Key takeaways

- Streams expose change records through offsets; they are not permanent event logs.
- Standard streams can represent inserts, updates, and deletes.
- Committed consuming DML advances a stream offset; a SELECT does not.
- Tasks automate SQL and procedures through schedules or supported triggers.
- Production pipelines require deterministic deduplication, delete handling, monitoring and recovery plans.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

