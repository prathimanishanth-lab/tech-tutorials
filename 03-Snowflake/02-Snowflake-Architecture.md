# Snowflake Architecture

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Three layers: database storage, virtual warehouse compute, and cloud services. Snowflake-managed internal storage is distinct from external cloud stages.

## Real-world scenario

Design isolated ETL and reporting compute over shared curated tables.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
SELECT CURRENT_WAREHOUSE(), CURRENT_DATABASE(), CURRENT_SCHEMA();
```

## Knowledge check questions and guidance

### 1. What are the three architecture layers?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. Can warehouses read the same tables?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. What happens when a warehouse is suspended?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Draw the storage/compute/cloud-services layers and describe one query end to end.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **snowflake architecture** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
