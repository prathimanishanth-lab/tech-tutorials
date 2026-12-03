# Snowflake Architecture

**Series:** Snowflake Technical Learning Notes | Tutorial 02  
**Level:** Beginner to Intermediate  
**Focus:** Storage, compute, cloud services, query processing and workload isolation

## Learning objectives

- Explain Snowflake's three architectural layers.
- Describe micro-partitions and partition pruning.
- Configure virtual warehouses for different workloads.
- Understand the query execution lifecycle.
- Relate Snowflake architecture to SQL Server and modern ELT pipelines.

## 1. Architecture overview

Snowflake uses a **multi-cluster, shared-data architecture**. Its managed storage is separate from the compute resources that process queries.

```text
                 CLOUD SERVICES
       (authentication, metadata, optimization)
                        |
          +-------------+-------------+
          |             |             |
      ETL Warehouse  BI Warehouse  Ad Hoc Warehouse
          |             |             |
          +-------------+-------------+
                        |
             SHARED DATABASE STORAGE
                 (micro-partitions)
```

All three warehouses can access the same underlying tables, subject to permissions.

## 2. Database storage layer

Snowflake manages internal table storage on the underlying cloud infrastructure. Data is organized into compressed, columnar **micro-partitions**.

### Micro-partitions

- Created and managed automatically as data is written.
- Store metadata such as value ranges, enabling pruning.
- Reduce unnecessary scans when query predicates align with data organization.
- Do not require manually creating traditional table partitions.

```sql
SELECT *
FROM SALES
WHERE SALE_DATE = '2026-01-01';
```

Snowflake may prune micro-partitions whose metadata indicates they cannot contain matching rows. Pruning effectiveness depends on data distribution and the query.

### Clustering

Clustering describes how related values are colocated across micro-partitions. For some large tables, a clustering key can improve pruning, but automatic clustering introduces maintenance costs. Measure benefits before enabling it.

## 3. Compute layer: virtual warehouses

A **virtual warehouse** supplies compute for SQL queries and supported data-processing workloads.

```sql
-- Requires warehouse creation privileges
CREATE WAREHOUSE IF NOT EXISTS ETL_WH
  WAREHOUSE_SIZE = 'MEDIUM'
  AUTO_SUSPEND = 300
  AUTO_RESUME = TRUE;
```

| Capability | Meaning |
|---|---|
| Scale up | Increase warehouse size for resource-intensive work |
| Scale out | Use multi-cluster warehouse capability to help with concurrency |
| Auto-suspend | Suspend idle compute after a configured period |
| Auto-resume | Resume when new work requires compute |
| Workload isolation | Separate ETL, BI and ad hoc queries onto different warehouses |

**Important:** Suspending a warehouse stops its compute resources; it does not delete stored tables.

### Example: workload isolation

```text
                 Shared storage
                  /    |    \
                 /     |     \
             ETL_WH  BI_WH  ANALYST_WH
               |       |        |
            Loads    Power BI  Exploration
```

Separate warehouses reduce direct competition for the same compute resources, though workloads can still affect shared account-level limits and costs.

## 4. Cloud services layer

Cloud services coordinate activities including:

- Authentication and authorization
- Metadata and object management
- SQL parsing and query optimization
- Transaction coordination
- Infrastructure orchestration

Cloud services are distinct from the user-managed virtual warehouses.

## 5. Query execution lifecycle

Consider:

```sql
SELECT CUSTOMER_ID, SUM(AMOUNT) AS TOTAL_AMOUNT
FROM SALES
GROUP BY CUSTOMER_ID;
```

A simplified lifecycle:

1. The request is authenticated and permissions are checked.
2. Snowflake parses and optimizes the SQL statement.
3. A virtual warehouse executes the plan, using cached data where applicable.
4. Required micro-partitions are read, filtered and aggregated.
5. Results are returned; eligible results may benefit from result caching.

Use **Query History** and **Query Profile** to investigate scans, joins, spilling, queuing and execution time.

## 6. Caching concepts

Snowflake uses several caching mechanisms, including:

- **Persisted query results:** Eligible repeated queries may reuse prior results when conditions allow.
- **Warehouse data cache:** Running warehouses may retain previously accessed data locally; suspending a warehouse loses this local cache.
- **Metadata:** Helps query planning and pruning.

Do not assume every repeated query will be served from cache.

## 7. Snowflake compared with SQL Server

| SQL Server environment | Snowflake architecture |
|---|---|
| Storage and compute often share server resources | Storage is separated from virtual warehouse compute |
| Indexes and statistics support optimization | Micro-partition metadata, pruning and clustering support optimization |
| Execution plan tools | Query Profile |
| Server sizing and resource management | Warehouse sizing, suspension and concurrency settings |
| SQL Server Agent | Snowflake Tasks or external orchestration |

These are conceptual comparisons, not exact feature replacements.

## 8. Practical Azure data engineering architecture

```text
SQL Server
    |
    v
Azure Data Factory
    |
    v
Azure Data Lake Storage Gen2
    |
    v
Snowflake external stage + COPY INTO
    |
    v
RAW tables -> STAGING transformations -> CURATED tables
    |
    v
Power BI
```

Typical responsibilities:

1. Extract and land approved source data.
2. Load files into raw tables using authorized storage integration.
3. Transform data using an ETL warehouse.
4. Expose curated tables or views to reporting users on a BI warehouse.
5. Monitor correctness, access, performance and compute cost.

## 9. Troubleshooting architecture-related issues

| Symptom | Investigate |
|---|---|
| Queries queue during busy periods | Warehouse concurrency, size and multi-cluster configuration |
| Large table scans | Query predicates, pruning, data distribution and Query Profile |
| High compute cost | Warehouse runtime, idle time, size and workload patterns |
| Slow query after warehouse resume | Cold local cache, warehouse size and query plan |
| BI slows during ETL | Whether ETL and BI share the same warehouse |

## 10. Knowledge check

1. **What are Snowflake's three layers?** Database storage, compute and cloud services.
2. **What is a virtual warehouse?** Compute used to execute supported workloads.
3. **What are micro-partitions?** Automatically managed units of table storage.
4. **What is pruning?** Skipping micro-partitions that cannot satisfy a query predicate.
5. **Can two warehouses query the same table?** Yes, subject to permissions.
6. **What happens when a warehouse suspends?** Compute stops while persistent table storage remains.
7. **What is scaling up?** Increasing warehouse size.
8. **What is scaling out?** Adding warehouse clusters for concurrency, when configured.
9. **What is Query Profile?** A tool for understanding query execution and bottlenecks.
10. **Why isolate ETL and BI workloads?** To reduce resource contention and manage performance and costs independently.

## 11. Hands-on exercises

- [ ] Sketch the three architecture layers.
- [ ] Create a small sandbox warehouse with auto-suspend enabled.
- [ ] Run a sample aggregation query and inspect Query History.
- [ ] Compare a selective query predicate with a broad scan in Query Profile.
- [ ] Design separate ETL and BI warehouses for a reporting pipeline.
- [ ] Explain the cost implications of warehouse size and idle time.

## 12. Key takeaways

- Snowflake separates managed table storage from query compute.
- Virtual warehouses enable independent sizing and workload isolation.
- Micro-partition metadata can reduce scans through pruning.
- Cloud services handle coordination, optimization and access-related operations.
- Architecture decisions should balance performance, concurrency, governance and cost.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)

