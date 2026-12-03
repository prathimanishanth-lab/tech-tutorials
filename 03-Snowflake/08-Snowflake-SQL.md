# Snowflake SQL for Data Engineers

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Practice CTEs, QUALIFY, ROW_NUMBER, MERGE, window functions, NULL handling, semi-structured access, and SCD Type 2 logic.

## Real-world scenario

Deduplicate incoming loan updates by latest modification timestamp before merging.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
SELECT LOAN_ID, AMOUNT
FROM LEARNING_DB.RAW.LOANS
QUALIFY ROW_NUMBER() OVER (PARTITION BY LOAN_ID ORDER BY AMOUNT DESC) = 1;
```

## Knowledge check questions and guidance

### 1. What does QUALIFY do?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. MERGE versus INSERT?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How do you implement SCD Type 2?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Write a MERGE using a deduplicated staging source and explain insert/update conditions.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **snowflake sql for data engineers** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
