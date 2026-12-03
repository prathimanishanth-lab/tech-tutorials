# Snowflake Cost Optimization

**Track:** Snowflake Data Engineering Learning Series  
**Audience:** Data engineers and analytics practitioners  
**Level:** Beginner to Advanced

## Learning objectives

- Explain the main components of Snowflake spending.
- Estimate virtual warehouse credits and compare runtime with cost.
- Configure auto-suspend, auto-resume, warehouse sizing and multi-cluster settings.
- Understand serverless feature and storage charges.
- Monitor consumption, use resource monitors and allocate costs to workloads.
- Apply a measurable optimization plan to ETL, Power BI and ad hoc workloads.

## 1. What drives Snowflake cost?

Snowflake charges depend on the account's edition, cloud region, contract and services used. Major categories include:

| Cost category | What contributes | Common controls |
|---|---|---|
| Virtual warehouse compute | Warehouse size, running time and cluster count | Right-size, auto-suspend, isolate workloads |
| Serverless/managed compute | Features such as Snowpipe, automatic clustering, some tasks and optimization services | Monitor feature usage and configure only where useful |
| Storage | Active table data, historical versions and other retained storage | Retention and lifecycle management |
| Data transfer | Applicable movement across regions/clouds or outbound paths | Review architecture and data movement |
| Additional features | Feature-specific consumption and maintenance | Evaluate benefit against usage charges |

**Key takeaway:** Optimizing warehouse compute alone does not necessarily optimize total platform cost.

## 2. Compute credits and warehouse sizing

A running warehouse consumes credits at a rate associated with its size and type. Standard warehouse size steps generally double the credit rate.

| Standard size | Relative credit rate |
|---|---:|
| X-Small | 1x |
| Small | 2x |
| Medium | 4x |
| Large | 8x |
| X-Large | 16x |

These are **relative rates**, not a statement of currency pricing or guaranteed performance. Actual rates and available sizes depend on configuration.

### Simple cost calculation

For a continuously running single cluster, an illustrative estimate is:

`Credits = warehouse credit rate per hour × running hours × number of active clusters`

Example using relative rates:

- Small warehouse: 2 relative credits/hour × 2 hours = 4 credits.
- Medium warehouse: 4 relative credits/hour × 1 hour = 4 credits.

The larger warehouse finishes twice as quickly but uses the same illustrative credits. Real billing includes minimum start/resume billing and other workload factors. Benchmark instead of assuming larger always costs more or less.

## 3. Auto-suspend and auto-resume

Auto-suspend reduces idle warehouse compute. Auto-resume restarts compute when needed.

```sql
SHOW WAREHOUSES;

-- Sandbox example, requires suitable privileges.
CREATE WAREHOUSE IF NOT EXISTS REPORTING_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

ALTER WAREHOUSE REPORTING_WH
  SET AUTO_SUSPEND = 60 AUTO_RESUME = TRUE;
```

**Tradeoff:** Frequent suspend/resume cycles can incur minimum billing periods and lose local warehouse cache. Choose settings based on query arrival patterns, not only the smallest possible timeout.

## 4. Scaling up vs scaling out

- **Scale up:** Increase warehouse size for resource-heavy queries. Measure runtime and credits before and after.
- **Scale out:** Use multi-cluster warehouses for concurrency and queue reduction. Additional active clusters increase compute consumption.

```sql
-- Illustrative configuration; availability and privileges vary.
CREATE WAREHOUSE IF NOT EXISTS BI_MULTI_WH
  WAREHOUSE_SIZE = 'SMALL'
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = 'ECONOMY'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;
```

`ECONOMY` prioritizes cluster utilization to conserve credits; `STANDARD` is more responsive to concurrency. Evaluate dashboard latency and queuing when choosing.

## 5. Workload isolation and cost attribution

```text
Snowflake shared storage
          |
   +------+------+ 
   |      |      |
 ETL_WH  BI_WH  ADHOC_WH
   |      |      |
 Batch  Power BI  Exploration
```

Dedicated warehouses make it easier to identify expensive workloads, control idle time and prevent exploratory queries from disrupting reporting.

Example strategy:

| Workload | Initial approach | Measure |
|---|---|---|
| Nightly ETL | Suspend outside processing windows | Credits per successful batch |
| Power BI | Right-size for concurrency, auto-suspend | Dashboard latency and credits |
| Ad hoc analysis | Separate small warehouse | User/query usage and idle time |

## 6. Warehouse metering history

```sql
-- Requires access to SNOWFLAKE.ACCOUNT_USAGE; data may be delayed.
SELECT
  WAREHOUSE_NAME,
  DATE_TRUNC('DAY', START_TIME) AS USAGE_DAY,
  SUM(CREDITS_USED) AS CREDITS_USED
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE START_TIME >= DATEADD('DAY', -14, CURRENT_TIMESTAMP())
GROUP BY WAREHOUSE_NAME, DATE_TRUNC('DAY', START_TIME)
ORDER BY USAGE_DAY DESC, CREDITS_USED DESC;
```

This view supports warehouse-level attribution, but it does not represent every category of Snowflake cost. Use billing and organization usage views for a complete view.

## 7. Finding expensive queries

```sql
SELECT
  QUERY_ID,
  WAREHOUSE_NAME,
  TOTAL_ELAPSED_TIME,
  EXECUTION_TIME,
  QUEUED_OVERLOAD_TIME,
  BYTES_SCANNED,
  QUERY_TEXT
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('DAY', -7, CURRENT_TIMESTAMP())
ORDER BY TOTAL_ELAPSED_TIME DESC
LIMIT 20;
```

Long query duration does **not** directly equal credits attributable to that query, especially on shared warehouses with concurrent activity. Use workload context, warehouse metering and available query attribution views together.

## 8. Resource monitors

A **resource monitor** tracks credit usage for assigned warehouses or an account scope, depending on configuration, and can issue notifications or trigger suspension actions at thresholds.

```sql
-- Illustrative; requires privileges and suitable notification setup.
CREATE RESOURCE MONITOR IF NOT EXISTS LEARNING_MONITOR
  WITH CREDIT_QUOTA = 100
  FREQUENCY = MONTHLY
  START_TIMESTAMP = IMMEDIATELY
  TRIGGERS
    ON 75 PERCENT DO NOTIFY
    ON 100 PERCENT DO SUSPEND;

ALTER WAREHOUSE REPORTING_WH
  SET RESOURCE_MONITOR = LEARNING_MONITOR;
```

**Limitations:** Resource monitors are not comprehensive hard spending caps. They primarily govern supported warehouse credit usage, not all serverless services, storage or transfer charges. Suspension may not instantly stop all usage. Combine monitors with budgets, alerts and regular review.

## 9. Serverless feature costs

Some Snowflake capabilities consume managed compute outside a user virtual warehouse, such as:

- Snowpipe file ingestion
- Serverless tasks
- Automatic clustering
- Search Optimization Service maintenance
- Materialized view maintenance

Check feature-specific metering and account usage views. An idle user warehouse does not imply the account has zero compute-related charges.

## 10. Storage cost optimization

Storage usage can include:

- Active table data
- Time Travel historical versions
- Fail-safe storage for eligible permanent data
- Data retained through clones and changes
- Staged files and other supported storage categories

Practical controls:

1. Choose permanent, transient and temporary table types based on recovery requirements.
2. Review Time Travel retention settings.
3. Remove obsolete staging data and unused objects through approved lifecycle processes.
4. Track clone ownership and cleanup.
5. Avoid unnecessary duplicate snapshots or intermediate materializations.

Do not shorten retention solely to save money if recovery or compliance requirements need the data.

## 11. Query and pipeline optimization

Reducing wasted processing can reduce warehouse runtime:

- Improve partition pruning with selective filters.
- Avoid unnecessary `SELECT *` and repeated full scans.
- Deduplicate source data before expensive joins and `MERGE`.
- Monitor spill and query queuing in Query Profile.
- Choose sensible ingestion file sizes and batching.
- Compare incremental processing with full refreshes.
- Schedule nonurgent work to reduce unnecessary warehouse starts.

Always verify that an optimization preserves business results.

## 12. Real-world scenario: Power BI and ad hoc workloads

**Problem:** A reporting warehouse remains active between dashboard refreshes, while analyst queries create unpredictable load.

**Plan:**

1. Review warehouse metering and query arrival patterns.
2. Identify idle windows and peak concurrency.
3. Set an appropriate auto-suspend value.
4. Move ad hoc queries to `ADHOC_WH`.
5. Right-size `BI_WH` using representative dashboard tests.
6. Evaluate multi-cluster scaling only if queuing justifies it.
7. Monitor daily credits, dashboard latency and failed/queued queries.

**Success criteria:** Lower credits without unacceptable reporting latency or lost functionality.

## 13. Before-and-after measurement template

| Metric | Baseline | After change | Goal |
|---|---|---|---|
| Warehouse credits/day | Record actual | Record actual | Reduce unnecessary usage |
| Idle runtime/day | Record actual | Record actual | Reduce idle time |
| P95 dashboard latency | Record actual | Record actual | Maintain acceptable response |
| Query queue time | Record actual | Record actual | Avoid increased queuing |
| ETL batch duration | Record actual | Record actual | Meet processing window |
| Data quality failures | Record actual | Record actual | No regression |

Do not fill these fields with invented values. Collect measurements from your own environment.

## 14. Troubleshooting cost spikes

| Symptom | Possible cause | Investigation |
|---|---|---|
| Warehouse credits jump | Size change, longer runtime or more clusters | Warehouse history and configuration |
| Idle spending | Auto-suspend disabled or long timeout | Warehouse settings and query arrival |
| Higher cost after tuning | More compute without proportional runtime gain | Compare credits and execution metrics |
| Costs rise with warehouses suspended | Serverless features, storage or transfer | Feature-level metering and billing views |
| Reporting cost unpredictable | Ad hoc and BI share compute | Workload attribution and isolation |
| Resource monitor did not stop spending | Charges outside monitored scope or timing | Monitor scope, alerts and usage category |

## 15. Knowledge check: questions and answers

1. **What drives Snowflake cost?** Compute, managed services, storage, data transfer and feature-specific usage.
2. **What is a credit?** A unit used to meter applicable Snowflake consumption.
3. **Why does warehouse size matter?** Larger sizes have higher running credit rates.
4. **What does auto-suspend do?** Stops idle warehouse compute after a configured interval.
5. **What does auto-resume do?** Restarts suspended compute when needed.
6. **Can a larger warehouse be cost-effective?** Yes, if reduced runtime offsets its higher rate.
7. **What is scaling out?** Adding clusters to handle concurrency.
8. **Why isolate ad hoc workloads?** To control contention and attribute usage.
9. **What is a resource monitor?** A threshold-based credit monitoring/control mechanism for supported warehouse usage.
10. **Does a resource monitor cap all Snowflake charges?** No.
11. **What are serverless charges?** Usage charges for managed compute features outside user warehouses.
12. **How does Time Travel affect cost?** Retained historical versions can increase storage usage.
13. **Can zero-copy clones increase storage cost?** Yes, as versions and changes accumulate.
14. **How do you investigate a cost spike?** Compare metering, configuration, queries and feature usage.
15. **What should a tuning benchmark measure?** Runtime, credits, concurrency and correctness.

## 16. Hands-on exercises

- [ ] Inspect warehouse sizes and auto-suspend settings using `SHOW WAREHOUSES`.
- [ ] Create a disposable X-Small reporting warehouse in a sandbox.
- [ ] Compare illustrative credit estimates for Small and Medium warehouses.
- [ ] Query 14 days of warehouse metering history where authorized.
- [ ] Identify long-running and queued queries.
- [ ] Draft a resource monitor and explain its limitations.
- [ ] Design separate ETL, BI and ad hoc warehouses.
- [ ] Create a before-and-after cost optimization scorecard.
- [ ] Suspend or remove disposable compute when finished.

## 17. Cost-control checklist

- [ ] Auto-suspend enabled where appropriate.
- [ ] Warehouse sizes reviewed against actual workloads.
- [ ] Multi-cluster limits justified by concurrency.
- [ ] ETL, BI and ad hoc costs attributable.
- [ ] Resource monitors and budget alerts configured appropriately.
- [ ] Serverless feature consumption reviewed.
- [ ] Storage retention and clone lifecycle documented.
- [ ] Query performance measured alongside credits.
- [ ] Production changes reviewed for service-level impact.

## 18. Key takeaways

- Snowflake cost is broader than virtual warehouse runtime.
- Auto-suspend, right-sizing and workload isolation are practical starting points.
- Resource monitors help with supported warehouse credits but are not universal spending caps.
- Serverless features and retained storage require separate monitoring.
- Optimize for business performance, correctness and total consumption together.

## Further reading

- [Snowflake documentation](https://docs.snowflake.com/)
- [Snowflake SQL reference](https://docs.snowflake.com/en/sql-reference)
