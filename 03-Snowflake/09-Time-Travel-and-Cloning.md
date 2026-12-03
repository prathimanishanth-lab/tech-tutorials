# Time Travel, Fail-safe and Zero-Copy Cloning

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain Time Travel, Fail-safe and zero-copy cloning and their different purposes.
- Query historical table versions and recover accidental changes.
- Understand retention periods and object-type limitations.
- Clone tables, schemas and databases safely for testing.
- Consider permissions, dependencies, storage costs and recovery procedures.

## 1. Three capabilities at a glance

| Capability | Main purpose | Typical use |
|---|---|---|
| Time Travel | Access historical data within configured retention | Undo accidental updates or inspect earlier values |
| Fail-safe | Last-resort, Snowflake-assisted recovery for eligible permanent data | Exceptional disaster recovery situations |
| Zero-copy cloning | Create a logical copy initially sharing underlying storage | Test changes without immediately duplicating all table data |

```text
Snowflake table data
      |
      +--> Time Travel: earlier table versions (within retention)
      |
      +--> Fail-safe: separate last-resort recovery period (eligible data)
      |
      +--> Zero-copy clone: independent logical object, shared initial storage
```

## 2. Time Travel fundamentals

Time Travel lets you query, clone or restore historical data as supported by the object and its retention settings.

Typical use cases:

- Inspect values before an accidental update.
- Recover a dropped table within its retention window.
- Compare source data before and after an ETL run.
- Create a point-in-time clone for investigation.

**Important:** Time Travel is bounded by retention. It is not unlimited historical archiving.

## 3. Retention settings

`DATA_RETENTION_TIME_IN_DAYS` controls the Time Travel retention period for supported objects. Permitted values depend on account edition and object type. Standard Edition generally supports up to 1 day; higher editions can support longer retention for eligible permanent objects. Transient and temporary objects have more limited retention and no Fail-safe.

```sql
-- Inspect relevant object settings.
SHOW PARAMETERS LIKE 'DATA_RETENTION_TIME_IN_DAYS'
  IN TABLE LEARNING_DB.RAW.LOANS;

-- Example for a sandbox permanent table, subject to edition and privileges:
ALTER TABLE LEARNING_DB.RAW.LOANS
  SET DATA_RETENTION_TIME_IN_DAYS = 1;
```

Do not change production retention without assessing recovery requirements and storage cost.

## 4. Hands-on lab: recover an accidental update

> Use only synthetic data in a sandbox. These commands create or replace a disposable table.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;

CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOANS_RECOVERY_LAB (
  LOAN_ID NUMBER,
  AMOUNT NUMBER(12,2),
  STATUS VARCHAR(20)
);

INSERT INTO LEARNING_DB.RAW.LOANS_RECOVERY_LAB VALUES
  (1001, 15000.00, 'ACTIVE'),
  (1002, 8200.00, 'ACTIVE');

-- Record a query ID for a stable point-in-time reference.
SELECT * FROM LEARNING_DB.RAW.LOANS_RECOVERY_LAB ORDER BY LOAN_ID;
```

In Snowsight Query History, capture the query ID of the final SELECT as `<SELECT_QUERY_ID>` before proceeding.

```sql
-- Simulate an accidental change.
UPDATE LEARNING_DB.RAW.LOANS_RECOVERY_LAB
SET AMOUNT = 0;

-- Inspect the earlier version using your recorded query ID.
SELECT *
FROM LEARNING_DB.RAW.LOANS_RECOVERY_LAB
  AT (STATEMENT => '<SELECT_QUERY_ID>')
ORDER BY LOAN_ID;
```

The `AT` statement ID must be a real query ID from the same account and within available retention. A query ID is more reliable for this lab than guessing a timestamp.

### Recover using a point-in-time clone

```sql
-- Create a separate recovered copy; do not overwrite the source blindly.
CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOANS_RECOVERED
CLONE LEARNING_DB.RAW.LOANS_RECOVERY_LAB
  AT (STATEMENT => '<SELECT_QUERY_ID>');

SELECT * FROM LEARNING_DB.RAW.LOANS_RECOVERED;
```

Validate counts, sums and business keys before deciding whether to restore the production object. For an existing target, use an approved transactional correction or controlled replacement process.

## 5. UNDROP for accidentally dropped objects

Snowflake supports `UNDROP` for eligible dropped objects within their Time Travel retention.

```sql
-- Disposable example only:
CREATE TABLE LEARNING_DB.RAW.TEMP_RECOVERY_DEMO (ID NUMBER);
DROP TABLE LEARNING_DB.RAW.TEMP_RECOVERY_DEMO;
UNDROP TABLE LEARNING_DB.RAW.TEMP_RECOVERY_DEMO;
```

If a new object has reused the same name, resolve the naming conflict before restoring. `UNDROP` is not available after the applicable retention period expires.

## 6. What is Fail-safe?

Fail-safe is a **separate, last-resort recovery period** for eligible permanent table data after Time Travel retention ends. It is intended for exceptional recovery circumstances and is **not** a user-queryable historical feature.

Key distinctions:

- Snowflake assistance is required for Fail-safe recovery.
- Fail-safe is not a substitute for planned backups or routine restores.
- Eligible permanent data has a seven-day Fail-safe period after Time Travel; transient and temporary tables do not have Fail-safe.
- Recovery is not guaranteed to meet the same speed or flexibility as Time Travel.

## 7. Permanent vs transient vs temporary tables

| Table type | Time Travel | Fail-safe | Typical use |
|---|---|---|---|
| Permanent | Supported, subject to configured retention | Yes, for eligible data | Important persistent datasets |
| Transient | Limited retention | No | Rebuildable intermediate datasets |
| Temporary | Session-scoped with limited retention | No | Session working data |

Choose table types based on recoverability, lifecycle and cost, not only convenience.

## 8. What is zero-copy cloning?

Zero-copy cloning creates a new logical object that initially references existing underlying storage. It avoids immediately copying all table data.

After cloning:

- Source and clone can be modified independently.
- New or changed data may create additional storage usage.
- Cloning does not automatically duplicate every object or external resource dependency.
- Access privileges and supported object behavior must be reviewed.

```text
Original table ------> Shared initial micro-partitions
       |                         ^
       +--> Clone --------------+

Later changes to source or clone create new storage versions as needed.
```

## 9. Clone a table

```sql
-- Requires the source table to exist and appropriate privileges.
CREATE TABLE IF NOT EXISTS LEARNING_DB.RAW.LOANS_TEST
CLONE LEARNING_DB.RAW.LOANS;
```

For a self-contained lab:

```sql
CREATE OR REPLACE TABLE LEARNING_DB.RAW.CLONE_SOURCE (
  ID NUMBER, VALUE VARCHAR
);
INSERT INTO LEARNING_DB.RAW.CLONE_SOURCE VALUES (1, 'Original');

CREATE OR REPLACE TABLE LEARNING_DB.RAW.CLONE_COPY
CLONE LEARNING_DB.RAW.CLONE_SOURCE;

UPDATE LEARNING_DB.RAW.CLONE_COPY
SET VALUE = 'Changed in clone'
WHERE ID = 1;

SELECT * FROM LEARNING_DB.RAW.CLONE_SOURCE;
SELECT * FROM LEARNING_DB.RAW.CLONE_COPY;
```

Expected: the source still contains `Original`; the clone contains `Changed in clone`.

## 10. Clone a schema or database

```sql
-- Illustrative sandbox operations; require privileges and available objects.
CREATE SCHEMA LEARNING_DB.STAGING_TEST
CLONE LEARNING_DB.STAGING;

-- A database clone can also be created:
-- CREATE DATABASE LEARNING_DB_TEST CLONE LEARNING_DB;
```

Cloning a schema or database may include supported contained objects, but not every object type or external dependency behaves identically. Review tasks, streams, integrations, grants and environment-specific references before using a clone for testing.

## 11. Point-in-time cloning

You can combine cloning with Time Travel to create an earlier version, when the source version is within retention.

```sql
CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOANS_BEFORE_CHANGE
CLONE LEARNING_DB.RAW.LOANS_RECOVERY_LAB
  AT (STATEMENT => '<SELECT_QUERY_ID>');
```

This is useful for investigating ETL mistakes without immediately replacing the current source table.

## 12. Storage and cost considerations

- Time Travel retains historical data versions and can increase storage charges.
- Fail-safe retention for eligible permanent data has storage implications.
- Zero-copy clones initially share storage, but updates and inserts can increase total storage.
- Dropping a source table does not necessarily free all shared storage while clones or retained versions still reference it.
- Clones used for testing should have ownership, lifecycle and cleanup policies.

## 13. Real-world loan analytics scenario

A scheduled transformation accidentally overwrites loan amounts in a reporting table.

Recommended recovery workflow:

1. Stop or isolate the faulty pipeline to prevent further changes.
2. Identify the affected table, time window and transformation.
3. Check retention and whether a suitable historical version exists.
4. Query the earlier data with Time Travel.
5. Create a point-in-time clone for validation.
6. Compare row counts, loan IDs, balances and downstream dependencies.
7. Restore through a reviewed and approved change process.
8. Resume processing and monitor reconciliation results.

For testing a revised ETL procedure, clone a relevant schema into a controlled sandbox rather than modifying production data.

## 14. Troubleshooting

| Symptom | Possible cause | Next step |
|---|---|---|
| Historical query fails | Requested point outside retention | Inspect retention and query ID/timestamp |
| UNDROP fails | Retention expired or naming conflict | Check dropped object history and names |
| Clone has unexpected permissions | Grants/ownership differ from expectations | Review roles and clone behavior |
| Clone test changes production references | Hard-coded database names or external dependencies | Inspect SQL, tasks, stages and integrations |
| Storage usage remains high | Retained versions or shared clone references | Review storage lifecycle and retention |
| Recovery cannot use Fail-safe directly | Fail-safe is not self-service | Follow the Snowflake support process |

## 15. Knowledge check: questions and answers

1. **What is Time Travel?** Access to supported historical data versions within retention.
2. **What is Fail-safe?** A separate last-resort recovery mechanism for eligible permanent data.
3. **Can users query Fail-safe data directly?** No.
4. **What is zero-copy cloning?** A logical clone initially sharing underlying storage.
5. **Does cloning immediately duplicate all table storage?** No.
6. **Can source and clone be changed independently?** Yes.
7. **What determines Time Travel retention?** Object settings, object type and account edition limits.
8. **Do transient tables have Fail-safe?** No.
9. **What is `UNDROP`?** Restoration of an eligible dropped object within retention.
10. **How can you recover an accidental update?** Inspect historical data and use a controlled correction or point-in-time clone.
11. **Can you clone a schema?** Yes, subject to supported object behavior and privileges.
12. **What increases clone storage usage?** New and changed data and retained versions.
13. **Is Fail-safe a routine backup strategy?** No.
14. **Why validate a recovery clone?** To ensure counts, keys and values are correct before restoration.
15. **Why review cloned tasks and integrations?** They may reference environment-specific resources or require additional configuration.

## 16. Hands-on exercises

- [ ] Create a permanent sample table and insert synthetic rows.
- [ ] Record a query ID before updating the table.
- [ ] Query historical values with `AT (STATEMENT => ...)`.
- [ ] Create a point-in-time recovery clone.
- [ ] Compare source and recovered row counts and totals.
- [ ] Create a zero-copy clone and update only the clone.
- [ ] Inspect retention settings on a sandbox table.
- [ ] Demonstrate `UNDROP` on a disposable table.
- [ ] Document recovery and cleanup procedures.

## 17. Key takeaways

- Time Travel supports historical access and self-service recovery within retention.
- Fail-safe is separate, limited and not directly user-accessible.
- Zero-copy cloning is efficient for testing and point-in-time investigation.
- Retention and clones can affect storage costs.
- Always validate recovery results and environment dependencies before production changes.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
