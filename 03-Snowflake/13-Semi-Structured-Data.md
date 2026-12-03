# Semi-Structured Data

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners

## Learning objectives

- Explain the main concepts in your own words.
- Connect the topic to a realistic data engineering workflow.
- Demonstrate relevant Snowflake SQL or operational steps.
- Answer scenario-based review questions.

## Core concepts

VARIANT stores semi-structured values; PARSE_JSON parses JSON strings; colon/path notation accesses fields; LATERAL FLATTEN expands arrays.

## Real-world scenario

Process loan application JSON payloads with nested customer details.

## Practical example

> Run examples only in a sandbox with suitable privileges. Some statements are illustrative and require setup or objects from earlier lessons.

```sql
WITH src AS (SELECT PARSE_JSON('{"customer":{"id":101},"tags":["new","online"]}') AS v)
SELECT v:customer.id::NUMBER AS customer_id, f.value::STRING AS tag
FROM src, LATERAL FLATTEN(INPUT => v:tags) f;
```

## Knowledge check questions and guidance

### 1. What is VARIANT?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 2. How does FLATTEN work?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

### 3. How do you cast JSON fields?

**Study guidance:** Define the concept, explain the relevant Snowflake mechanism, and give an example from the scenario above. Discuss operational tradeoffs or limitations where appropriate.

## Hands-on exercise

Load a sample JSON document and extract nested values and arrays.

**Check your result:** Explain what changed, how you validated it, and what you would monitor in production.

## Common pitfalls

- Treating Snowflake as identical to SQL Server hosted on a virtual machine.
- Ignoring permissions, data quality, retries, and operational monitoring.
- Optimizing for query speed without considering compute cost.

## Key takeaways

Explain **semi-structured data** using a concise definition, one architectural or SQL example, and one practical business outcome.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

[Back to tutorial index](README.md)
