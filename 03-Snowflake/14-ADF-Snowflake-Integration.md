# Azure Data Factory and Snowflake Integration

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

ADF can orchestrate SQL Server extraction, ADLS landing, Snowflake loading and downstream validation. Plan authentication, incremental watermarks, error handling and monitoring.

## Real-world scenario

SQL Server -> ADF -> ADLS Gen2 -> Snowflake RAW -> curated marts -> Power BI.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
-- Illustrative load after configuring an authorized external stage:
-- COPY INTO LEARNING_DB.RAW.LOANS FROM @AZURE_LOAN_STAGE;
```

## Knowledge check questions and guidance

### 1. Where does ADF orchestration stop and Snowflake transformation start?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. How would you retry safely?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How do you secure ADLS access?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Draw a pipeline with watermark extraction, staging, COPY, transformation, audit logging and alerts.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **azure data factory and snowflake integration** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
