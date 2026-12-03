# Snowpipe and Continuous Ingestion

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain Snowpipe architecture and managed continuous file ingestion.
- Distinguish Snowpipe, bulk `COPY INTO`, and Snowpipe Streaming.
- Configure a pipe and understand cloud event notifications.
- Monitor ingestion, diagnose failures, and recover missed files.
- Design reliable, secure, cost-aware incremental pipelines.

## 1. What is Snowpipe?

**Snowpipe** is Snowflake's managed service for continuously loading newly arriving files from a stage into a table. A pipe stores a `COPY INTO <table>` definition. Snowpipe can be triggered automatically by supported cloud event notifications or invoked through supported interfaces.

Unlike an explicitly executed bulk `COPY INTO`, classic Snowpipe uses Snowflake-managed ingestion compute rather than a user-selected virtual warehouse.

```text
Source system -> Cloud storage -> New-file event
                                    |
                                    v
                              Event notification
                                    |
                                    v
                               Snowpipe pipe
                                    |
                                    v
                            Snowflake RAW table
                                    |
                                    v
                          Validation / transformation
```

**Key distinction:** Snowpipe ingests **files**. Snowpipe Streaming ingests **rows** through streaming interfaces without first staging files.

## 2. Snowpipe vs COPY INTO vs Snowpipe Streaming

| Feature | Bulk `COPY INTO` | Snowpipe | Snowpipe Streaming |
|---|---|---|---|
| Input | Staged files | Newly arriving staged files | Rows from streaming clients/connectors |
| Trigger | Explicit SQL command | Notifications or supported invocation | Streaming API/client writes |
| Compute | Selected virtual warehouse | Managed ingestion compute | Managed streaming ingestion infrastructure |
| Typical pattern | Scheduled batch | Continuous file arrivals | Low-latency events |
| Monitoring | COPY output and history | Pipe status and copy history | Streaming/client and channel monitoring |

Choose based on required latency, source format, throughput, operational complexity and cost.

## 3. Snowpipe components

1. **Source files:** CSV, JSON, Parquet or other supported formats.
2. **Stage:** Internal or external location containing files.
3. **File format:** Parsing rules for the source data.
4. **Pipe:** Named Snowflake object containing a loading definition.
5. **Notification mechanism:** Cloud storage events, where auto-ingest is configured.
6. **Target table:** Destination for loaded rows.
7. **Monitoring:** Pipe status, ingestion history, errors and reconciliation.

## 4. Cloud event notifications

Auto-ingest typically relies on cloud storage events delivered through supported provider integrations.

| Platform | Typical integration concept |
|---|---|
| AWS | S3 event notifications with supported messaging integration |
| Azure | Azure Event Grid and supported messaging integration |
| Google Cloud | Cloud Storage notifications and Pub/Sub integration |

Cloud-side setup differs by provider and may require administrators to create and authorize notification integrations. Event notifications are not a substitute for monitoring: delayed, missing or duplicate events must be considered in pipeline design.

## 5. Prepare a sandbox table and file format

> Examples are illustrative. Run only in a sandbox with suitable privileges. Auto-ingest requires additional cloud configuration and may incur charges.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;

CREATE TABLE IF NOT EXISTS LEARNING_DB.RAW.LOAN_EVENTS (
    LOAN_ID NUMBER(18,0),
    AMOUNT NUMBER(12,2),
    EVENT_TIME TIMESTAMP_NTZ
);

CREATE FILE FORMAT IF NOT EXISTS LEARNING_DB.RAW.LOAN_CSV_FMT
    TYPE = CSV
    SKIP_HEADER = 1
    FIELD_OPTIONALLY_ENCLOSED_BY = '"';
```

For a local demonstration, create a named internal stage:

```sql
CREATE STAGE IF NOT EXISTS LEARNING_DB.RAW.LOAN_STAGE
    FILE_FORMAT = LEARNING_DB.RAW.LOAN_CSV_FMT;
```

## 6. Create a pipe

A simple pipe definition for files already accessible in the stage:

```sql
CREATE PIPE IF NOT EXISTS LEARNING_DB.RAW.LOAN_PIPE AS
COPY INTO LEARNING_DB.RAW.LOAN_EVENTS
FROM @LEARNING_DB.RAW.LOAN_STAGE
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.LOAN_CSV_FMT);
```

This creates a pipe **without** cloud auto-ingest. It does not automatically process arbitrary local file uploads. For testing, upload a compatible file using a supported client and use the supported refresh mechanism, subject to its limitations.

### External-stage auto-ingest pattern

```sql
-- Assumes the external stage and notification integration exist
-- and are authorized for the cloud storage event source.
CREATE PIPE IF NOT EXISTS LEARNING_DB.RAW.AZURE_LOAN_PIPE
    AUTO_INGEST = TRUE
    INTEGRATION = 'AZURE_NOTIFICATION_INT'
AS
COPY INTO LEARNING_DB.RAW.LOAN_EVENTS
FROM @LEARNING_DB.RAW.AZURE_LOAN_STAGE
FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.LOAN_CSV_FMT);
```

**Important:** The `INTEGRATION` setting is a pipe notification integration name; it is distinct from the storage integration used by an external stage. Cloud notification configuration and supported syntax must match the provider and Snowflake setup. This is a template, not a ready-to-run deployment.

## 7. How Snowpipe processes new files

1. A producer writes a complete file to cloud object storage.
2. The cloud provider emits a supported object-created event.
3. The configured notification channel delivers the event to Snowflake.
4. Snowpipe queues the file and loads its rows using the pipe definition.
5. Snowflake records load outcomes and errors.
6. Downstream transformations consume validated data.

**Operational guidance:** Prefer immutable files with unique paths, and publish only completed files. Avoid overwriting files at the same path as a normal ingestion strategy.

## 8. Pipe management and monitoring

```sql
SHOW PIPES IN SCHEMA LEARNING_DB.RAW;

DESCRIBE PIPE LEARNING_DB.RAW.LOAN_PIPE;

SELECT SYSTEM$PIPE_STATUS('LEARNING_DB.RAW.LOAN_PIPE');
```

The pipe status result can expose execution state and pending-file or notification information, depending on the pipe configuration.

Review copy history:

```sql
SELECT *
FROM TABLE(
    LEARNING_DB.INFORMATION_SCHEMA.COPY_HISTORY(
        TABLE_NAME => 'LEARNING_DB.RAW.LOAN_EVENTS',
        START_TIME => DATEADD('DAY', -1, CURRENT_TIMESTAMP())
    )
);
```

The visibility and retention of history depend on the interface and privileges. Account usage views can have reporting latency.

## 9. Pausing and resuming a pipe

```sql
-- Requires suitable privileges.
ALTER PIPE LEARNING_DB.RAW.LOAN_PIPE
    SET PIPE_EXECUTION_PAUSED = TRUE;

ALTER PIPE LEARNING_DB.RAW.LOAN_PIPE
    SET PIPE_EXECUTION_PAUSED = FALSE;
```

Pausing does not delete files from storage. Understand notification retention and missed-file recovery before leaving ingestion paused for long periods.

## 10. Refreshing missed files

`ALTER PIPE ... REFRESH` can enqueue eligible staged files for ingestion, within documented scope and age limitations.

```sql
-- Use carefully after verifying the intended stage path and file set.
ALTER PIPE LEARNING_DB.RAW.LOAN_PIPE REFRESH;
```

It is **not** an unrestricted historical backfill tool. For large or older backfills, use an explicitly managed bulk `COPY INTO` process and reconcile results. Avoid accidentally duplicating business records.

## 11. Error handling and recovery

Typical failures include:

| Symptom | Possible cause | Investigation |
|---|---|---|
| No files loaded | Missing notification or wrong stage path | Cloud events, integration, pipe status |
| Access denied | Storage or notification permissions | Cloud identity and Snowflake grants |
| Rows rejected | Invalid CSV/JSON or incompatible target types | File format, COPY history and error details |
| Backlog grows | Ingestion throughput or event delays | Pipe status and arrival rate |
| Duplicate business records | Repeated source rows or reprocessing | Business keys, batch IDs and deduplication |
| Unexpected latency | File arrival pattern, event delivery or ingestion delay | End-to-end timestamps and monitoring |

Recovery workflow:

1. Confirm that the expected files exist in the stage.
2. Check pipe status and notification integration health.
3. Inspect load history and error details.
4. Correct permissions, file formats or malformed source data.
5. Requeue eligible files or perform a controlled backfill.
6. Validate target row counts, business keys and freshness.
7. Record the incident and add monitoring to prevent recurrence.

## 12. Idempotency and duplicate handling

Snowpipe maintains file-load tracking, but **file-level tracking does not guarantee unique business records**. A producer might create multiple files containing the same loan event.

Recommended design:

- Use immutable file paths and stable batch identifiers.
- Include source event IDs or business keys.
- Land into a raw table with ingestion metadata when useful.
- Deduplicate and apply `MERGE` into curated tables.
- Reconcile file counts, row counts and source totals.
- Treat retry and backfill logic as part of normal operations.

## 13. Snowpipe Streaming overview

Snowpipe Streaming is a separate ingestion capability for writing rows through supported clients and connectors without staging files first. It can be appropriate for low-latency event ingestion.

Considerations include client/channel behavior, ordering and offset management, recovery, throughput, and the specific streaming architecture supported by your Snowflake environment. Do not assume file-based pipe DDL or event notifications apply to streaming ingestion.

## 14. Cost and performance considerations

- Snowpipe uses managed ingestion resources and has its own usage-based charges.
- Many tiny files can increase operational overhead and cost.
- Choose sensible file sizes and batching based on latency needs.
- Monitor ingestion backlog, errors, freshness and billed usage.
- Compare Snowpipe against scheduled bulk loads for predictable batches.
- Consider downstream transformation compute separately from ingestion costs.

## 15. Real-world scenario: application loan events

```text
Loan application
      |
      v
Frequent JSON/CSV exports
      |
      v
Azure Data Lake Storage Gen2
      |
      v
Event Grid / notification integration
      |
      v
Snowpipe -> RAW.LOAN_EVENTS
      |
      v
Validation + deduplication
      |
      v
Curated loan reporting tables
      |
      v
Power BI
```

**Design checkpoints:** Source freshness, file completeness, authorized storage access, error monitoring, late-arriving events, duplicate keys and reconciliation.

## 16. Knowledge check: questions and answers

1. **What is Snowpipe?** Managed continuous ingestion of newly arriving staged files.
2. **How is it different from bulk COPY?** Bulk COPY is explicitly run using a warehouse; Snowpipe uses managed ingestion compute.
3. **What triggers auto-ingest?** Supported cloud storage events delivered through a configured notification integration.
4. **What is a pipe?** A Snowflake object containing a file-loading definition.
5. **What does `AUTO_INGEST = TRUE` mean?** The pipe is configured for automatic ingestion from supported notifications.
6. **Can an internal stage be used?** Yes for supported pipe loading patterns, but cloud event-based auto-ingest is configured for supported external storage integrations.
7. **How do you check pipe status?** `SYSTEM$PIPE_STATUS`.
8. **How do you inspect loaded files?** Copy history and relevant monitoring views.
9. **What is pipe refresh?** A mechanism to enqueue eligible staged files within documented limits.
10. **Does Snowpipe guarantee unique business rows?** No; implement deduplication separately.
11. **What if a file is malformed?** Inspect load errors, correct the file or parsing, and reprocess safely.
12. **How do you monitor latency?** Compare source arrival, ingestion and target availability timestamps.
13. **What is Snowpipe Streaming?** Row-based ingestion without staged files.
14. **When choose Snowpipe?** When files arrive frequently and automated loading is valuable.
15. **When choose bulk COPY?** For controlled batch loads or backfills.

## 17. Hands-on exercises

- [ ] Sketch a cloud event to Snowpipe architecture.
- [ ] Create a sandbox table, file format, internal stage and pipe.
- [ ] Inspect the pipe using `SHOW PIPES` and `DESCRIBE PIPE`.
- [ ] Explore `SYSTEM$PIPE_STATUS` output.
- [ ] Design an Azure external-stage auto-ingest configuration on paper.
- [ ] Identify monitoring checkpoints for missing or rejected files.
- [ ] Describe how to backfill older files without duplicating loan records.
- [ ] Compare Snowpipe, bulk COPY and Snowpipe Streaming for three source scenarios.

## 18. Key takeaways

- Snowpipe automates staged-file ingestion with managed compute.
- Auto-ingest depends on correctly configured cloud notifications and permissions.
- Pipe status, copy history and reconciliation are essential operational controls.
- File tracking is not a replacement for business-key deduplication.
- Snowpipe Streaming is a distinct row-ingestion approach.
- Design for retries, backfills, security, cost and freshness from the start.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
