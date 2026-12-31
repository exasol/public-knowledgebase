# Why Exasol CPU Usage Does Not Always Reach 100 Percent

## Problem

A query reports **57% CPU usage**, while **EXA_MONITOR_DAILY.CPU_AVG shows 70%**.

Why does the query not use 100% CPU? Why does the database not use the remaining CPU capacity?

The two values describe different activity and time periods. Neither value alone proves a performance problem.

## What the values mean

| Value | Meaning |
|---|---|
| Query CPU: 57% | CPU usage attributed to this statement over its execution, relative to total system CPU capacity. |
| Daily CPU_AVG: 70% | The daily average of the database monitoring CPU measurements, covering all database activity. |

A daily average can include busy periods at 100% CPU and quieter periods. It does not show the CPU usage specifically during this query.

Also, **CPU and RESOURCES are different**: CPU reports measured consumption; RESOURCES reports the allocated CPU share. A CPU value of 57% does not mean that a 57% limit was configured.

## A simple example

The following examples describe CPU usage over the same interval. They are illustrations, not calculations from the daily average.

| Query A uses | Other queries use | Total CPU used |
|---:|---:|---:|
| 57% | 43% | **100%** |
| 57% | 13% | **70%** |

In the first example, the CPU is fully used even though Query A uses only 57%.

In the second example, 30% remains available. Query A can use more CPU only if it has additional work ready to run and database scheduling allows it.

## Why available CPU may remain unused

More CPU cannot help a query while it is waiting for data or for an earlier processing step to finish. For example:

- Data must arrive from storage or another node before processing can continue.
- A processing step has limited parallelism: only a few calculations can run at the same time.
- One node finishes its work earlier and waits for another node.

Other queries may use the available CPU if they have suitable work ready. Continuous 100% CPU usage is possible, but cannot be guaranteed for every workload.

Concurrent queries explain how CPU time is shared. Their presence alone does not explain why CPU capacity remained available.

## How to investigate

1. Compare the query's execution period with **EXA_MONITOR_LAST_DAY**, rather than a whole-day average. The detailed monitoring CPU value is the maximum across nodes, so inspect each node separately when checking load balance.
2. Review the query's execution profile to identify processing steps, waits and limited parallelism.
3. Check **RESOURCES**, the consumer-group **CPU_WEIGHT**, and **NICE** to understand scheduling. Even a query in SYS_CONSUMER_GROUP shares CPU time with other work.

CPU percentages alone cannot identify the cause. Assess them together with the execution profile, query duration and per-node monitoring.

## References

- [EXA_DBA_AUDIT_SQL: CPU, RESOURCES and consumer-group information](https://docs.exasol.com/db/latest/sql_references/system_tables/statistical/exa_dba_audit_sql.htm)
- [EXA_MONITOR_DAILY](https://docs.exasol.com/db/latest/sql_references/system_tables/statistical/exa_monitor_daily.htm)
- [EXA_MONITOR_LAST_DAY](https://docs.exasol.com/db/latest/sql_references/system_tables/statistical/exa_monitor_last_day.htm)
- [Exasol Resource Manager](https://docs.exasol.com/db/latest/database_concepts/resource_manager.htm)

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
