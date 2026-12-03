# Data Loading and Stages

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Stages point to internal or external file locations. File formats describe CSV, JSON or Parquet. COPY INTO loads files into tables. Validate rejected rows and load history.

## Real-world scenario

Land SQL Server exports in ADLS Gen2, then load them to RAW tables.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
CREATE FILE FORMAT IF NOT EXISTS LEARNING_DB.RAW.CSV_FMT TYPE = CSV SKIP_HEADER = 1;
CREATE STAGE IF NOT EXISTS LEARNING_DB.RAW.LOAD_STAGE FILE_FORMAT = LEARNING_DB.RAW.CSV_FMT;
-- After uploading a compatible CSV to the stage:
-- COPY INTO LEARNING_DB.RAW.LOANS FROM @LEARNING_DB.RAW.LOAD_STAGE;
```

## Knowledge check questions and guidance

### 1. Internal versus external stage?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. How does COPY INTO prevent reloading unchanged files?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How do you investigate bad records?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Prepare a CSV with two columns, upload it to an internal stage, load it and inspect COPY results.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **data loading and stages** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
