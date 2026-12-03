# Virtual Warehouses

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Virtual warehouses provide query compute. Resize for heavier queries; multi-cluster warehouses can help concurrency. Auto-suspend and auto-resume control idle compute.

## Real-world scenario

Separate nightly ETL from Power BI reporting to reduce resource contention.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
CREATE WAREHOUSE IF NOT EXISTS DEMO_WH WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;
```

## Knowledge check questions and guidance

### 1. Scaling up versus scaling out?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. What is auto-suspend?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How do you diagnose queued queries?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Create a test warehouse, inspect its settings, and suspend it when finished.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **virtual warehouses** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
