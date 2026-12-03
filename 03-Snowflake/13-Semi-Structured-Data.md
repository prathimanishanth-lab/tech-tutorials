# Semi-Structured Data in Snowflake

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain JSON and other semi-structured formats in Snowflake.
- Use `VARIANT`, `OBJECT`, and `ARRAY` appropriately.
- Parse, navigate, cast, and validate nested JSON fields.
- Expand arrays with `LATERAL FLATTEN`.
- Load JSON and Parquet files from stages.
- Build a reliable loan application transformation pipeline.
- Troubleshoot schema drift, NULLs, duplicates, and performance.

## 1. What is semi-structured data?

Semi-structured data contains fields and relationships without requiring every record to have the same fixed relational columns. Examples include JSON, XML, Avro and Parquet. Snowflake supports several of these formats and can query nested values.

Example loan application JSON:

```json
{
  "application_id": "APP-1001",
  "customer": {"id": 101, "name": "Ava"},
  "loan": {"amount": 15000.50, "currency": "AUD"},
  "documents": [
    {"type": "ID", "verified": true},
    {"type": "INCOME", "verified": false}
  ]
}
```

## 2. VARIANT, OBJECT and ARRAY

| Type | Purpose |
|---|---|
| `VARIANT` | Stores a value of a supported semi-structured type |
| `OBJECT` | Key/value collection |
| `ARRAY` | Ordered collection of elements |

`VARIANT` can contain nested objects, arrays, numbers, strings, Boolean values and JSON null values.

```sql
SELECT PARSE_JSON('{"customer":{"id":101},"tags":["new","online"]}') AS PAYLOAD;
```

## 3. Practice environment

> Run only in a sandbox with suitable privileges. All sample records are synthetic.

```sql
CREATE DATABASE IF NOT EXISTS LEARNING_DB;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.RAW;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.STAGING;
CREATE SCHEMA IF NOT EXISTS LEARNING_DB.MART;

CREATE OR REPLACE TABLE LEARNING_DB.RAW.LOAN_APPLICATION_JSON (
  INGESTED_AT TIMESTAMP_NTZ DEFAULT CURRENT_TIMESTAMP(),
  PAYLOAD VARIANT
);

INSERT INTO LEARNING_DB.RAW.LOAN_APPLICATION_JSON (PAYLOAD)
SELECT PARSE_JSON('{
  "application_id":"APP-1001",
  "customer":{"id":101,"name":"Ava"},
  "loan":{"amount":15000.50,"currency":"AUD"},
  "documents":[{"type":"ID","verified":true},{"type":"INCOME","verified":false}]
}');

INSERT INTO LEARNING_DB.RAW.LOAN_APPLICATION_JSON (PAYLOAD)
SELECT PARSE_JSON('{
  "application_id":"APP-1002",
  "customer":{"id":102,"name":"Noah"},
  "loan":{"amount":8200,"currency":"AUD"},
  "documents":[{"type":"ID","verified":true}]
}');
```

## 4. PARSE_JSON and TRY_PARSE_JSON

- `PARSE_JSON()` converts a valid JSON string into a `VARIANT` value; malformed input raises an error.
- `TRY_PARSE_JSON()` returns SQL NULL for invalid JSON instead of raising a parsing error.
- `TO_JSON()` serializes a VARIANT value to a JSON string.

```sql
SELECT PARSE_JSON('{"loan_id":1001}') AS PARSED;
SELECT TRY_PARSE_JSON('{invalid json}') AS SAFE_PARSE;
SELECT TO_JSON(PARSE_JSON('{"loan_id":1001}')) AS JSON_TEXT;
```

Validate malformed source records separately so they are not silently lost.

## 5. Navigating nested JSON

Use colon notation and dot or bracket paths:

```sql
SELECT
  PAYLOAD:application_id::STRING AS APPLICATION_ID,
  PAYLOAD:customer.id::NUMBER AS CUSTOMER_ID,
  PAYLOAD:customer.name::STRING AS CUSTOMER_NAME,
  PAYLOAD:loan.amount::NUMBER(12,2) AS LOAN_AMOUNT,
  PAYLOAD:loan.currency::STRING AS CURRENCY
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON;
```

A JSON key's case and spelling matter. For unusual keys or spaces, use quoted path components or bracket notation.

### Array element access

```sql
SELECT
  PAYLOAD:application_id::STRING AS APPLICATION_ID,
  PAYLOAD:documents[0].type::STRING AS FIRST_DOCUMENT_TYPE
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON;
```

Array indexes start at zero.

## 6. Casting and safe conversion

Values extracted from VARIANT often need explicit conversion to relational types.

```sql
SELECT
  PAYLOAD:loan.amount::NUMBER(12,2) AS AMOUNT,
  TRY_TO_NUMBER(PAYLOAD:loan.amount::STRING, 12, 2) AS SAFE_AMOUNT,
  PAYLOAD:documents[0].verified::BOOLEAN AS VERIFIED
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON;
```

Use `TRY_` conversion functions when data may be malformed, and record conversion failures for review. Avoid silently replacing invalid financial amounts with zero.

## 7. LATERAL FLATTEN

`FLATTEN` expands arrays or objects into rows. `LATERAL` lets the table function reference values from the current source row.

```sql
SELECT
  a.PAYLOAD:application_id::STRING AS APPLICATION_ID,
  f.INDEX AS DOCUMENT_INDEX,
  f.VALUE:type::STRING AS DOCUMENT_TYPE,
  f.VALUE:verified::BOOLEAN AS VERIFIED
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON a,
LATERAL FLATTEN(INPUT => a.PAYLOAD:documents) f
ORDER BY APPLICATION_ID, DOCUMENT_INDEX;
```

Expected: two document rows for APP-1001 and one for APP-1002.

### Important FLATTEN output fields

| Field | Meaning |
|---|---|
| `VALUE` | Element value |
| `INDEX` | Array position, where applicable |
| `KEY` | Object key, where applicable |
| `PATH` | Path to the element |
| `THIS` | Current compound value context |

### Preserving records with empty arrays

```sql
SELECT
  a.PAYLOAD:application_id::STRING AS APPLICATION_ID,
  f.VALUE:type::STRING AS DOCUMENT_TYPE
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON a,
LATERAL FLATTEN(INPUT => a.PAYLOAD:documents, OUTER => TRUE) f;
```

`OUTER => TRUE` can preserve rows when the expansion produces no elements. Interpret the resulting NULL values carefully.

## 8. OBJECT and ARRAY construction

```sql
SELECT OBJECT_CONSTRUCT(
  'loan_id', 1001,
  'amount', 15000.50,
  'status', 'ACTIVE'
) AS LOAN_OBJECT;

SELECT ARRAY_CONSTRUCT('ID', 'INCOME', 'ADDRESS') AS DOCUMENT_TYPES;
```

These functions are useful when generating nested output for APIs or downstream applications.

## 9. Loading JSON files from a stage

Create a JSON file format and stage:

```sql
CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.JSON_FMT
  TYPE = JSON;

CREATE OR REPLACE STAGE LEARNING_DB.RAW.JSON_STAGE
  FILE_FORMAT = LEARNING_DB.RAW.JSON_FMT;
```

Upload a compatible JSON file using a supported client or Snowsight upload workflow, then load it:

```sql
-- Run only after files are uploaded to the stage.
-- COPY INTO LEARNING_DB.RAW.LOAN_APPLICATION_JSON (PAYLOAD)
-- FROM (SELECT $1 FROM @LEARNING_DB.RAW.JSON_STAGE)
-- FILE_FORMAT = (FORMAT_NAME = LEARNING_DB.RAW.JSON_FMT);
```

For production, validate the supported COPY transformation syntax and file layout, and capture file names and ingestion timestamps for traceability.

## 10. Parquet and other file formats

Parquet is a columnar file format commonly used in data lakes. Snowflake can read Parquet through stages with a suitable file format and mapping strategy.

```sql
CREATE OR REPLACE FILE FORMAT LEARNING_DB.RAW.PARQUET_FMT
  TYPE = PARQUET;
```

Unlike JSON text, Parquet has typed columnar structure. Confirm field names, types, nested structures and the desired target schema before loading.

## 11. Transform JSON into relational tables

Create a curated application table:

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOAN_APPLICATIONS AS
SELECT
  PAYLOAD:application_id::STRING AS APPLICATION_ID,
  PAYLOAD:customer.id::NUMBER AS CUSTOMER_ID,
  PAYLOAD:customer.name::STRING AS CUSTOMER_NAME,
  PAYLOAD:loan.amount::NUMBER(12,2) AS AMOUNT,
  PAYLOAD:loan.currency::STRING AS CURRENCY,
  INGESTED_AT
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON;
```

Create a child table for documents:

```sql
CREATE OR REPLACE TABLE LEARNING_DB.MART.LOAN_DOCUMENTS AS
SELECT
  a.PAYLOAD:application_id::STRING AS APPLICATION_ID,
  f.INDEX AS DOCUMENT_INDEX,
  f.VALUE:type::STRING AS DOCUMENT_TYPE,
  f.VALUE:verified::BOOLEAN AS VERIFIED
FROM LEARNING_DB.RAW.LOAN_APPLICATION_JSON a,
LATERAL FLATTEN(INPUT => a.PAYLOAD:documents) f;
```

This produces a normalized parent/child model suitable for analytics and BI reporting.

## 12. Missing keys, JSON null and SQL NULL

A missing JSON key, an explicit JSON `null`, and SQL NULL are not identical in all expressions.

```sql
SELECT
  PARSE_JSON('{"a":null}') AS SAMPLE,
  IS_NULL_VALUE(PARSE_JSON('{"a":null}'):a) AS JSON_NULL_FLAG,
  PARSE_JSON('{"a":null}'):missing IS NULL AS MISSING_KEY_FLAG;
```

Check for missing and null values explicitly, especially when deriving required fields such as application IDs and loan amounts.

## 13. Schema evolution and data quality

Semi-structured sources may add, remove or rename keys over time.

Recommended controls:

1. Retain the original payload in a raw landing table.
2. Validate mandatory fields and expected data types.
3. Use tolerant parsing where appropriate, but log invalid records.
4. Track schema changes and new keys.
5. Version transformation logic when upstream contracts change.
6. Reconcile source documents with curated rows.
7. Deduplicate by a stable application/event identifier.

## 14. Performance and cost considerations

- Extract frequently queried fields into typed relational columns when beneficial.
- Filter early and avoid unnecessary repeated `FLATTEN` operations.
- Be aware that flattening multiple arrays can multiply rows.
- Review Query Profile for scans, joins and large intermediate results.
- Use appropriate warehouse sizes and auto-suspend.
- Compare runtime and credits after changes.

Semi-structured flexibility does not remove the need for data modeling and query tuning.

## 15. Real-world scenario: loan application events

```text
Loan application API
        |
        v
JSON payloads in ADLS Gen2
        |
        v
Snowflake stage / ingestion
        |
        v
RAW.LOAN_APPLICATION_JSON (VARIANT)
        |
        +--> Extract customer and loan attributes
        |
        +--> FLATTEN document arrays
        |
        v
MART.LOAN_APPLICATIONS + MART.LOAN_DOCUMENTS
        |
        v
Power BI reporting
```

**Operational checks:** Unique application IDs, valid amounts, mandatory customer IDs, malformed JSON, missing documents, late events and sensitive data access.

## 16. Troubleshooting guide

| Symptom | Possible cause | Investigation |
|---|---|---|
| JSON parsing fails | Malformed JSON | Validate source and use TRY_PARSE_JSON for diagnostics |
| Nested field returns NULL | Missing key or wrong case/path | Inspect payload and path expression |
| Numeric cast fails | Invalid value or type | TRY_TO_NUMBER and data-quality logging |
| More rows than expected | FLATTEN expands arrays | Review parent/child grain and array cardinality |
| Records disappear after FLATTEN | Empty/missing arrays | Consider OUTER => TRUE |
| Reporting query is slow | Repeated large JSON scans or expansions | Extract typed fields and inspect Query Profile |
| Unexpected NULL behavior | JSON null vs SQL NULL | Test IS_NULL_VALUE and IS NULL |

## 17. Knowledge check: questions and answers

1. **What is semi-structured data?** Data with flexible fields and nested relationships.
2. **What is VARIANT?** A Snowflake type that stores supported semi-structured values.
3. **What is OBJECT?** A key/value collection.
4. **What is ARRAY?** An ordered collection of values.
5. **What does PARSE_JSON do?** Converts JSON text to a VARIANT value.
6. **What does TRY_PARSE_JSON do?** Returns NULL rather than an error for invalid JSON.
7. **How do you access nested fields?** Colon and dot/bracket path notation.
8. **How do you cast a JSON number?** Use an explicit cast such as `::NUMBER`.
9. **What is FLATTEN?** A table function that expands nested arrays or objects into rows.
10. **Why use LATERAL?** To reference the current source row in the table function.
11. **What does OUTER => TRUE do?** Preserves rows for zero-element expansions with NULL output fields.
12. **How do you load JSON?** Configure a JSON file format, stage and COPY INTO workflow.
13. **What is schema drift?** Changes in source field structure over time.
14. **How do you handle invalid amounts?** Validate, log errors and avoid silent business-value changes.
15. **Why extract typed columns?** To simplify analytics, validation and potentially improve performance.

## 18. Hands-on exercises

- [ ] Create a table with a VARIANT payload.
- [ ] Insert two synthetic loan application JSON documents.
- [ ] Extract customer ID, name, amount and currency.
- [ ] Expand document arrays using LATERAL FLATTEN.
- [ ] Test a missing key and an explicit JSON null.
- [ ] Try parsing malformed JSON safely.
- [ ] Create relational application and document tables.
- [ ] Reconcile source application count with curated table count.
- [ ] Explain how you would manage source schema changes.

## 19. Key takeaways

- VARIANT, OBJECT and ARRAY support flexible nested data.
- PARSE_JSON and path expressions enable direct JSON querying.
- LATERAL FLATTEN turns arrays into relational rows.
- Explicit casting, null handling and data-quality checks are essential.
- Raw payload retention plus curated relational tables is a practical analytics pattern.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
