# Virtual Warehouses

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain the purpose and architecture of virtual warehouses.
- Understand warehouse types, sizes, scaling and concurrency.
- Configure auto-suspend, auto-resume and multi-cluster settings.
- Monitor performance, queuing and credit consumption.
- Design separate ETL, BI and ad hoc workloads.

## 1. What is a virtual warehouse?

A **virtual warehouse** is a compute resource in Snowflake that runs SQL queries and supported data processing workloads. It does not store permanent table data. Multiple warehouses can access the same Snowflake-managed tables, subject to permissions.

```text
            Snowflake Cloud Services
                     |
          +----------+----------+
          |          |          |
        ETL_WH     BI_WH    ANALYST_WH
          |          |          |
          +----------+----------+
                     |
              Shared Storage
```

**Key distinction:** A database holds logical data objects; a warehouse supplies processing power.

## 2. Warehouse sizes

For standard warehouse sizes, each size step generally doubles compute capacity and the hourly credit rate.

| Size | Relative compute / credit rate | Example use |
|---|---:|---|
| X-Small | 1x | Development and light queries |
| Small | 2x | Modest reporting |
| Medium | 4x | Regular transformations |
| Large | 8x | Heavier processing |
| X-Large | 16x | Resource-intensive analytics |

Actual query speed does not necessarily double when size doubles. Benchmark representative workloads. Larger sizes and different warehouse types may be available.

## 3. Scaling up vs scaling out

### Scaling up

Increase warehouse size to give a query more compute and memory.

```sql
ALTER WAREHOUSE ETL_WH SET WAREHOUSE_SIZE = 'LARGE';
```

Useful when a heavy transformation spills to storage or needs more resources. Tune SQL first when inefficient scans or joins are the root cause.

### Scaling out

Use a **multi-cluster warehouse** to add compute clusters for concurrent queries. This primarily addresses throughput and queuing, not single-query speed.

```text
BI_WH
  |-- Cluster 1
  |-- Cluster 2
  +-- Cluster 3
```

## 4. Warehouse types and workload selection

Snowflake supports standard warehouses for general SQL processing and Snowpark-optimized warehouses for certain memory-intensive Snowpark workloads, where available. Select based on the workload rather than assuming one type is universally faster.

| Workload | Typical approach |
|---|---|
| Scheduled ETL | Dedicated warehouse, sized for batch runtime |
| Power BI dashboards | Separate reporting warehouse; monitor concurrency |
| Ad hoc exploration | Small isolated warehouse with auto-suspend |
| Memory-intensive Snowpark processing | Evaluate Snowpark-optimized warehouse if appropriate |

## 5. Creating a warehouse

> Run only in a sandbox with suitable privileges. Warehouse usage may incur charges.

```sql
CREATE WAREHOUSE IF NOT EXISTS DEMO_WH
  WAREHOUSE_TYPE = 'STANDARD'
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

USE WAREHOUSE DEMO_WH;
SELECT CURRENT_WAREHOUSE();
```

`AUTO_SUSPEND = 60` means suspend after approximately 60 seconds of inactivity. `AUTO_RESUME = TRUE` allows automatic restart when work arrives.

## 6. Warehouse lifecycle and management

```sql
SHOW WAREHOUSES;

ALTER WAREHOUSE DEMO_WH SET WAREHOUSE_SIZE = 'SMALL';
ALTER WAREHOUSE DEMO_WH SUSPEND;
ALTER WAREHOUSE DEMO_WH RESUME;

-- Remove only a disposable learning warehouse:
-- DROP WAREHOUSE DEMO_WH;
```

Suspending compute does not remove tables or data. A resumed warehouse may have a cold local data cache.

## 7. Single-cluster and multi-cluster warehouses

| Single cluster | Multi-cluster |
|---|---|
| One cluster handles queries | Multiple clusters can handle concurrent queries |
| Simpler and often suitable for batch jobs | Useful for variable BI or application concurrency |
| Resize to increase resources | Configure minimum and maximum clusters |
| Monitor queueing and runtime | Monitor additional cluster credit consumption |

```sql
-- Availability and configuration depend on account edition and privileges.
CREATE WAREHOUSE IF NOT EXISTS BI_MULTI_WH
  WAREHOUSE_SIZE = 'SMALL'
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = 'STANDARD'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;
```

**Scaling policies:** `STANDARD` favors starting clusters to reduce queuing; `ECONOMY` aims to conserve credits by keeping clusters more fully utilized. Test against your actual concurrency patterns.

## 8. Concurrency and queued queries

Many users querying one warehouse can cause overload queuing. Diagnose before increasing compute:

1. Inspect Query History and the warehouse load chart.
2. Check queue time versus actual execution time.
3. Identify overlapping ETL, dashboard and ad hoc workloads.
4. Tune inefficient SQL and consider separating workloads.
5. Consider multi-cluster capacity when concurrency is the primary issue.

**Important:** A larger single cluster may help query execution but does not always solve high concurrency.

## 9. Cost and credit management

Compute usage is billed in credits based on warehouse size and running time. Warehouse starts/resumes have a minimum billing period, and further running time is billed according to Snowflake's rules. Storage and some managed services are billed separately.

Good practices:

- Configure auto-suspend and auto-resume.
- Avoid oversized, idle warehouses.
- Isolate workloads to make usage attributable.
- Monitor warehouse metering history and resource monitors.
- Compare query runtime *and* credits before/after resizing.
- Avoid frequent suspend/resume cycles without considering minimum billing and cache effects.

A larger warehouse can finish faster but may cost more, less, or approximately the same depending on the workload.

## 10. Monitoring SQL

```sql
SHOW WAREHOUSES;

-- Requires access to SNOWFLAKE.ACCOUNT_USAGE.
-- Account Usage data can be delayed.
SELECT
    WAREHOUSE_NAME,
    START_TIME,
    CREDITS_USED
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE START_TIME >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY START_TIME DESC;

SELECT
    QUERY_ID,
    WAREHOUSE_NAME,
    TOTAL_ELAPSED_TIME,
    EXECUTION_TIME,
    QUEUED_OVERLOAD_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('DAY', -1, CURRENT_TIMESTAMP())
ORDER BY START_TIME DESC
LIMIT 20;
```

Use **Snowsight Query History**, **Query Profile** and warehouse monitoring for more immediate troubleshooting.

## 11. Performance troubleshooting

| Symptom | Likely investigation | Potential response |
|---|---|---|
| Slow individual query | Query Profile, pruning, joins, spills | Tune SQL or scale up |
| High query queue time | Concurrent workload and warehouse load | Separate workloads or scale out |
| High idle credits | Auto-suspend settings | Reduce idle time |
| Slow first query after resume | Startup and cold cache | Balance responsiveness and cost |
| ETL disrupts reporting | Shared warehouse compute | Use separate ETL and BI warehouses |
| Increasing size does not help | Inefficient query plan | Optimize data access and SQL |

## 12. Real-world scenario: ETL and Power BI

A financial reporting platform runs nightly loan-data transformations and daytime Power BI dashboards.

**Recommended design:**

- `ETL_WH`: batch loads and transformations, scheduled and monitored.
- `BI_WH`: reporting queries, sized for expected concurrency.
- `ANALYST_WH`: isolated exploration with aggressive auto-suspend.

All warehouses read shared curated tables, while compute contention is reduced. Set roles, permissions, budgets and monitoring separately as needed.

## 13. Warehouse security and governance

Creating, modifying, operating and using warehouses requires appropriate privileges. Use role-based access control and least privilege.

Typical privilege concepts include:

- `USAGE` to run queries on a warehouse.
- `OPERATE` for operational actions such as suspend/resume.
- `MODIFY` for changing warehouse settings.
- `MONITOR` for warehouse monitoring visibility.

Grant only what a role needs; test access in a sandbox.

## 14. Knowledge check: questions and answers

1. **What is a virtual warehouse?** Compute used for SQL and supported processing workloads.
2. **Does it store permanent data?** No, Snowflake-managed storage is separate.
3. **What is scaling up?** Increasing warehouse size for more compute per cluster.
4. **What is scaling out?** Adding clusters for concurrency in a multi-cluster warehouse.
5. **What is auto-suspend?** Suspending idle compute after a configured interval.
6. **What is auto-resume?** Automatically restarting suspended compute when required.
7. **Why separate ETL and BI warehouses?** To isolate compute usage and manage workloads independently.
8. **Does a larger warehouse always make a query faster?** No; bottlenecks and query design matter.
9. **What causes queued queries?** Often more concurrent demand than a warehouse can serve promptly.
10. **How do you investigate queuing?** Query History, warehouse load and queued time.
11. **What is a multi-cluster warehouse?** A warehouse capable of using multiple clusters for concurrent work.
12. **What happens when a warehouse suspends?** Compute stops; stored tables remain.
13. **What happens to local cache on suspend?** The warehouse local data cache is lost.
14. **How can you reduce idle cost?** Use auto-suspend, right-sizing and monitoring.
15. **How do you choose warehouse size?** Benchmark representative workload performance, concurrency and credits.

## 15. Hands-on exercises

- [ ] Create `DEMO_WH` with X-Small size and auto-suspend.
- [ ] Run `SELECT CURRENT_WAREHOUSE()`.
- [ ] Inspect warehouse configuration with `SHOW WAREHOUSES`.
- [ ] Resize to Small and explain the tradeoff.
- [ ] Suspend and resume the warehouse.
- [ ] Review Query History for execution and queued time.
- [ ] Sketch separate ETL and BI warehouse designs.
- [ ] Suspend or remove disposable resources when finished.

## 16. Key takeaways

- Virtual warehouses are compute, not permanent storage.
- Scaling up helps resource-heavy queries; scaling out primarily helps concurrency.
- Auto-suspend, auto-resume and right-sizing are core cost controls.
- Workload isolation improves predictability for ETL and reporting.
- Measure query performance and credits rather than relying on warehouse size alone.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)


