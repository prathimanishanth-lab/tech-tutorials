# Snowflake Performance Tuning

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Diagnose slow SQL with Query History and Query Profile.
- Understand micro-partitions, pruning, clustering and clustering depth.
- Recognize expensive scans, joins, aggregations and spilling.
- Distinguish result caching, warehouse cache and metadata pruning.
- Investigate warehouse queuing, concurrency and sizing.
- Evaluate tuning changes using runtime, credits and correctness.

## 1. A systematic tuning approach

Snowflake performance tuning starts with evidence rather than immediately increasing warehouse size.

```text
Slow query
   |
   v
Query History + Query Profile
   |
   +--> Long queue? --------> Concurrency / warehouse configuration
   +--> Excessive scan? ----> Filters / pruning / clustering
   +--> Heavy joins? -------> Join logic / data volume / skew
   +--> Spilling? ----------> Memory pressure / SQL / warehouse size
   +--> Cache effects? -----> Compare like-for-like runs
   |
   v
Change one factor -> Validate results -> Compare time and credits
```

## 2. Micro-partitions

Snowflake automatically organizes table data into compressed, columnar micro-partitions. It maintains metadata such as value ranges that can help avoid reading irrelevant partitions.

**Micro-partitions are not the same as manually managed SQL Server partitions.** You do not create and maintain individual Snowflake micro-partitions yourself.

## 3. Partition pruning

**Pruning** means skipping micro-partitions that cannot satisfy a query predicate.

```sql
-- Potentially selective predicate
SELECT LOAN_ID, AMOUNT
FROM LEARNING_DB.RAW.LOANS
WHERE LOAN_DATE >= '2026-01-01'::DATE
  AND LOAN_DATE < '2026-02-01'::DATE;
```

This example requires a `LOAN_DATE` column. Actual pruning depends on data distribution and micro-partition metadata.

### Common reasons pruning is poor

- Filters do not narrow the data meaningfully.
- Relevant values are spread across many micro-partitions.
- Expressions obscure a useful filter pattern.
- Large scans are necessary for the business query.

**Compare:** A range predicate on a timestamp column is often preferable to applying a transformation to every row in the filter, but verify the actual plan.

## 4. Clustering and clustering depth

Clustering describes how similar values are organized across micro-partitions. Snowflake can maintain clustering keys on supported tables, but automatic clustering consumes resources.

```sql
-- Illustrative; evaluate cost and benefit before use.
ALTER TABLE LEARNING_DB.RAW.LOANS
CLUSTER BY (LOAN_DATE);
```

The table and column must exist, and the statement requires privileges. A clustering key is not automatically beneficial for small tables.

**Clustering depth** helps describe overlap among micro-partitions for clustering expressions. High overlap can indicate less effective pruning for some access patterns, but depth alone does not prove a query will be slow.

```sql
-- For an appropriately clustered table:
SELECT SYSTEM$CLUSTERING_INFORMATION('LEARNING_DB.RAW.LOANS');
```

Consider clustering when a large table is queried repeatedly using selective filters and measurements show meaningful benefit after maintenance cost.

## 5. Query History

Query History helps locate slow statements and distinguish execution time from queuing.

```sql
SELECT
    QUERY_ID,
    WAREHOUSE_NAME,
    START_TIME,
    TOTAL_ELAPSED_TIME,
    EXECUTION_TIME,
    QUEUED_OVERLOAD_TIME,
    BYTES_SCANNED,
    ROWS_PRODUCED
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY TOTAL_ELAPSED_TIME DESC
LIMIT 20;
```

`ACCOUNT_USAGE` requires appropriate privileges and has reporting latency. For recent troubleshooting, use Snowsight Query History.

## 6. Reading Query Profile

Open the query in **Snowsight > Query History > Query Profile**. Examine:

| Profile signal | What it suggests | Next investigation |
|---|---|---|
| Table scan dominates | Too much data scanned | Filters and pruning |
| Large join output | Join explosion or many-to-many relationship | Keys, duplicates and join conditions |
| Remote/local spill | Intermediate processing exceeded available memory | SQL shape, joins, aggregation, warehouse size |
| Expensive sort | Large ordering/window operation | Reduce rows before sort |
| High partitions scanned | Poor pruning or legitimately broad query | Access pattern and clustering |
| Queue time | Warehouse overload | Concurrency and isolation |

A profile identifies where resources are spent; it does not automatically prescribe the right fix.

## 7. Join optimization

Common performance problems include unnecessary joins, duplicate keys and large intermediate results.

```sql
-- Reduce source rows before joining where business logic permits.
WITH latest_loan AS (
  SELECT LOAN_ID, CUSTOMER_ID, AMOUNT
  FROM LEARNING_DB.RAW.LOAN_UPDATES
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY LOAN_ID
    ORDER BY MODIFIED_AT DESC, EVENT_ID DESC
  ) = 1
)
SELECT l.LOAN_ID, l.AMOUNT, c.CUSTOMER_NAME
FROM latest_loan l
JOIN LEARNING_DB.RAW.CUSTOMERS c
  ON l.CUSTOMER_ID = c.CUSTOMER_ID;
```

The example assumes the named tables and columns exist. Validate the expected join cardinality. Filtering or deduplicating can change results if done without business rules.

### Join checklist

1. Confirm key uniqueness on both sides.
2. Check expected one-to-one, one-to-many or many-to-many behavior.
3. Eliminate unused joins and columns.
4. Filter before joining where semantically safe.
5. Inspect join output row counts in Query Profile.

## 8. Spilling and memory pressure

Snowflake may spill intermediate data from memory to local or remote storage. Remote spilling can be especially costly to query latency.

Possible responses:

- Reduce unnecessary input rows and columns.
- Rework large joins, sorts and window calculations.
- Inspect skewed groups or high-cardinality aggregations.
- Test a larger warehouse if memory is the actual bottleneck.

Do not resize blindly if the root cause is an inefficient query or unexpected data multiplication.

## 9. Caching

| Cache concept | Behavior | Tuning implication |
|---|---|---|
| Persisted query result | Eligible repeated queries can reuse results | Compare cold and warm runs carefully |
| Warehouse local data cache | Running warehouse can reuse previously accessed data | Suspension removes local cache |
| Metadata | Helps optimization and pruning | Effective filtering can reduce scans |

Result reuse depends on eligibility and query/data conditions. A fast repeated query may reflect caching rather than an SQL improvement.

## 10. Warehouse sizing and concurrency

**Scale up:** Increase warehouse size for resource-intensive individual queries.  
**Scale out:** Use multi-cluster warehouses to help handle concurrent queries.

```sql
-- Requires warehouse privileges.
ALTER WAREHOUSE BI_WH SET WAREHOUSE_SIZE = 'MEDIUM';
```

Separate ETL, reporting and ad hoc warehouses when competing workloads cause contention.

| Symptom | More likely direction |
|---|---|
| One query spills heavily | SQL optimization; possibly scale up |
| Many queries wait in queue | Workload isolation or multi-cluster scaling |
| Idle compute costs are high | Auto-suspend and right-sizing |
| Query still slow on larger warehouse | Revisit plan, pruning and joins |

## 11. Search optimization and materialized views

For suitable workloads, Snowflake offers additional performance features:

- **Search Optimization Service:** Can accelerate certain selective access patterns; requires evaluating maintenance and storage costs.
- **Materialized views:** Store maintained results for supported queries; incur maintenance and storage charges.
- **Clustering:** Can improve pruning for large, repeatedly filtered tables.

These features are not universal replacements for good SQL and appropriate warehouse configuration. Check feature eligibility, restrictions and cost before enabling them.

## 12. Power BI performance scenario

**Problem:** A Power BI DirectQuery report takes 40 seconds to load because its Snowflake query scans a large loan fact table.

**Investigation:**

1. Capture the generated SQL and query ID.
2. Open Query Profile and review scan volume and partitions scanned.
3. Check date/customer filters and whether they are pushed down.
4. Review joins between fact and dimension tables.
5. Check queue time and concurrent BI workload.
6. Test a more selective query or curated reporting view.
7. Benchmark performance and credits on the same representative workload.

**Potential design improvement:** Create a curated reporting table or view with the required grain, filters and columns. Validate that the new result matches the original business definition.

## 13. Cost-aware benchmarking

Record before and after:

| Metric | Why it matters |
|---|---|
| Total elapsed time | User-perceived latency |
| Execution time | Query processing time |
| Queue time | Concurrency impact |
| Bytes/partitions scanned | Data access efficiency |
| Spill volume | Memory pressure |
| Warehouse size/runtime | Compute cost context |
| Result correctness | Prevents false optimization |

Use several comparable runs and document cache state. A change that halves runtime but quadruples credits may not be the best business choice.

## 14. Troubleshooting guide

| Problem | Possible cause | Recommended check |
|---|---|---|
| Full table scan | Weak filtering or poor pruning | Query Profile and predicates |
| Large join explosion | Duplicate or nonunique join keys | Cardinality and join conditions |
| Heavy remote spill | Memory-intensive plan | Spill metrics and SQL shape |
| High queued time | Warehouse overload | Warehouse load and concurrency |
| Performance varies | Cache, data volume or concurrency changes | Repeat controlled benchmarks |
| Clustering cost increases | Maintenance outweighs benefit | Compare pruning gains and credits |
| BI latency high | Broad generated SQL or shared compute | Query text, reporting model, isolation |

## 15. Knowledge check: questions and answers

1. **What is a micro-partition?** An automatically managed unit of Snowflake table storage.
2. **What is pruning?** Skipping micro-partitions that cannot match a predicate.
3. **What affects pruning?** Filter selectivity, data organization and metadata.
4. **What is clustering depth?** A measure related to micro-partition overlap for clustering expressions.
5. **When is clustering useful?** Large tables with repeated selective access patterns and proven benefit.
6. **What is Query Profile?** A breakdown of query execution operators and resource usage.
7. **What is spilling?** Moving intermediate data out of memory during execution.
8. **Why is remote spill concerning?** It can significantly increase latency.
9. **What is join explosion?** An unexpectedly large intermediate result from a join.
10. **What is result caching?** Reuse of eligible previous query results.
11. **What happens to local cache on suspend?** It is lost.
12. **When does scaling up help?** When a query needs more compute or memory.
13. **When does scaling out help?** When concurrency causes queuing.
14. **Does a larger warehouse always improve efficiency?** No; compare runtime and credits.
15. **What is a good tuning workflow?** Measure, diagnose, change, validate and compare.

## 16. Hands-on exercises

- [ ] Select a slow query in a sandbox.
- [ ] Record query ID, runtime, warehouse and bytes scanned.
- [ ] Inspect Query Profile and identify the most expensive operator.
- [ ] Compare a broad scan with a selective predicate.
- [ ] Inspect join cardinality and duplicate keys.
- [ ] Test a SQL rewrite without changing expected results.
- [ ] Compare elapsed time and compute usage.
- [ ] Explain whether resizing or multi-cluster scaling is justified.

## 17. Key takeaways

- Performance tuning starts with Query History and Query Profile.
- Pruning and sensible access patterns can reduce data scans.
- Clustering is a measured optimization with maintenance cost.
- Joins, spills and queuing require different remedies.
- Caching can distort benchmarks.
- Optimize for correctness, response time and credits together.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
 
