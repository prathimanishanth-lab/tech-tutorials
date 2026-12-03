# Performance Tuning

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Understand micro-partitions, pruning, clustering depth, Query Profile, spilling, caching, joins and warehouse queues. Tune SQL and access patterns before simply increasing compute.

## Real-world scenario

Investigate a slow Power BI query with high scan volume and poor pruning.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
SELECT QUERY_ID, QUERY_TEXT, TOTAL_ELAPSED_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
ORDER BY START_TIME DESC LIMIT 10;
```

## Knowledge check questions and guidance

### 1. What is micro-partition pruning?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. How do you use Query Profile?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. When does warehouse resizing help?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Choose a slow query, inspect scans and joins, then propose a measurable tuning change.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **performance tuning** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
