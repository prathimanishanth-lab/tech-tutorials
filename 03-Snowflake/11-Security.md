# Security and Governance

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

Learn RBAC, least privilege, account versus database roles, grants, masking policies, row access policies, network controls, and identity integration.

## Real-world scenario

Restrict sensitive customer information in reporting while allowing ETL service access.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
-- Illustrative role/grant setup (requires privileges):
CREATE ROLE IF NOT EXISTS REPORT_READER;
GRANT USAGE ON DATABASE LEARNING_DB TO ROLE REPORT_READER;
GRANT USAGE ON SCHEMA LEARNING_DB.RAW TO ROLE REPORT_READER;
GRANT SELECT ON TABLE LEARNING_DB.RAW.LOANS TO ROLE REPORT_READER;
```

## Knowledge check questions and guidance

### 1. How does RBAC work?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. What is a masking policy?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How would you secure a service account?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Design least-privilege access for ETL writers and BI readers.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **security and governance** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
