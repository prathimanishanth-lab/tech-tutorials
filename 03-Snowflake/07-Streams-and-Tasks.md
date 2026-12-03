# Streams and Tasks

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Streams expose change records for supported source objects and track an offset. Tasks execute SQL or procedures on a schedule or trigger. Consume streams transactionally and monitor staleness.

## Real-world scenario

Apply incremental changes from a raw loan table to a reporting table.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
CREATE STREAM IF NOT EXISTS LEARNING_DB.RAW.LOANS_STREAM ON TABLE LEARNING_DB.RAW.LOANS;
-- Query the stream to inspect change metadata:
SELECT * FROM LEARNING_DB.RAW.LOANS_STREAM;
```

## Knowledge check questions and guidance

### 1. What does a stream track?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. How do you schedule a task?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. What is stream staleness?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Design a MERGE that consumes a stream and explain how retries avoid duplicate business keys.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **streams and tasks** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
