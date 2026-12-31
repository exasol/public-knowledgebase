# Database A Is Slow: Tracing a Query Through a Virtual Schema to Database B

## Summary

Slow queries on an Exasol reporting database can depend on work performed on a source database accessed through a virtual schema. This article explains how to compare fast and slow executions, identify the source connection and generated SQL, and correlate audit records across both databases to locate the next investigation target.

## Problem

A customer requests a general health check of the reporting database `RPT_DEMO_A`. Its data volume has grown from **18 TiB to 31 TiB over the past three months**. During this period, users increasingly report slow queries, including queries that previously completed much faster. The customer wants to understand what is causing the slowdown and whether it is related to the database growth.

One reported example is the following query against a reporting view:

```sql
SELECT *
FROM REPORTING.V_ORDER_OVERVIEW
WHERE BRANCH_ID IN ('BR101', 'BR205');
```

The customer executes this query manually; it is not part of a scheduled job. According to the customer, the data relevant to this query has not changed substantially between the compared executions.

On **December 15, 2026**, an execution starting at **09:20** takes **25 minutes**. The same query, executed again at **11:20**, finishes in **3 minutes**. The investigation must explain the large runtime difference as well as assess the broader reports of declining query performance. At this stage, the cause and any relationship to the data growth are unknown.

## Environment and example

This article uses two Exasol databases. All names, addresses, IDs, timestamps, and measurements are synthetic. Replace them with values from your environment. All example timestamps use CET (UTC+01:00); align time zones and allow for clock differences when comparing real systems.

| Component | Example | Role |
| --- | --- | --- |
| Database A | `RPT_DEMO_A` | Receives the user's query |
| Reporting view on A | `REPORTING.V_ORDER_OVERVIEW` | Reads virtual tables through `VS_SOURCE` |
| Connection defined on A | `SOURCE_JDBC` | Connects to database B as `VS_READER` |
| Database B endpoint | `198.51.100.20:8563` | Hosts source schema `SOURCE_APP` |
| Client address observed by B | `192.0.2.10` | Example outbound address used by A |

Auditing must have been enabled on both databases, with the relevant records retained. The DBA system tables below require `SELECT ANY DICTIONARY`. For a non-Exasol source, use that system's query history and monitoring instead of the source-side Exasol SQL.

## Diagnosis

### 1. Compare the affected executions on database A

Start with the audit records for the query described in the Problem section. Run the following on **database A** to find candidate executions in the incident window. Verify their full SQL text before comparing them.

```sql
SELECT
    SESSION_ID,
    STMT_ID,
    START_TIME,
    DURATION,
    CPU,
    TEMP_DB_RAM_PEAK,
    ROW_COUNT
FROM EXA_DBA_AUDIT_SQL
WHERE START_TIME >= TIMESTAMP '2026-12-15 09:15:00'
  AND START_TIME <  TIMESTAMP '2026-12-15 11:24:00'
  AND COMMAND_NAME = 'SELECT'
  AND INSTR(UPPER(SQL_TEXT), 'V_ORDER_OVERVIEW') > 0
ORDER BY START_TIME;
```

Simplified example result:

| SESSION_ID | STMT_ID | START_TIME | DURATION (s) | CPU (%) | TEMP_DB_RAM_PEAK (MiB) | ROW_COUNT |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 1901000000000000001 | 4 | 2026-12-15 09:20:00 | 1500.000 | 0.0 | 192.0 | 12 |
| 1901000000000000002 | 4 | 2026-12-15 11:20:00 | 180.000 | 0.0 | 192.0 | 12 |

In this synthetic example, both executions also have the same SQL, scope schema, `MEDIUM` consumer group, `EXECUTE` mode, and successful outcome. The marked difference is runtime: **25 minutes versus 3 minutes**.

Other omitted measurements display `0.0`: `HDD_READ`, `NET`, `PERSISTENT_DB_RAM_PEAK`, and the populated local/cache/remote storage size and duration counters. Commit-only write measurements can be `NULL` for a `SELECT`; `NULL` must not be interpreted as zero.

Long runtime combined with zero reported CPU and storage activity is unusual. **Waiting for external data is one possible explanation**, so checking for virtual schema dependencies is a useful next step. These measurements do not establish the cause. An averaged `NET` value displayed as `0.0` does not exclude data transfer, and `REMOTE_*` storage counters do not measure SQL execution on database B.

For real executions, compare row counts, temporary memory, allocated `RESOURCES`, execution mode, and outcome before describing the runs as otherwise equivalent.

Reference: [EXA_DBA_AUDIT_SQL](https://docs.exasol.com/db/latest/sql_references/system_tables/statistical/exa_dba_audit_sql.htm).

### 2. Identify the virtual schemas and tables behind the query

Follow **How to Identify the Virtual Schemas Referenced by a Query** to identify the virtual schemas and tables referenced by the affected query, including through nested views.

For each identified virtual schema, continue with the connection lookup below. In this example, the virtual schema is `VS_SOURCE`.

### 3. Resolve the source connection

Run on **database A**:

```sql
SELECT PROPERTY_VALUE AS CONNECTION_NAME
FROM EXA_DBA_VIRTUAL_SCHEMA_PROPERTIES
WHERE SCHEMA_NAME = 'VS_SOURCE'
  AND PROPERTY_NAME = 'CONNECTION_NAME';
```

Example result: `SOURCE_JDBC`.

```sql
SELECT
    CONNECTION_NAME,
    CONNECTION_STRING,
    USER_NAME
FROM EXA_DBA_CONNECTIONS
WHERE CONNECTION_NAME = 'SOURCE_JDBC';
```

Example result, with a placeholder certificate fingerprint:

| CONNECTION_NAME | CONNECTION_STRING | USER_NAME |
| --- | --- | --- |
| SOURCE_JDBC | `jdbc:exa:198.51.100.20/<fingerprint>:8563` | VS_READER |

This identifies database B and its source account. The example uses JDBC for data retrieval. With the Exasol adapter, if `IMPORT_FROM_EXA` is enabled, also resolve the `EXA_CONNECTION` property: that connection handles data retrieval, while JDBC is used for metadata. Check the endpoint and account of the connection actually used for the query.

References: [Virtual schema properties](https://docs.exasol.com/db/latest/sql_references/system_tables/metadata/exa_dba_virtual_schema_properties.htm), [EXA_DBA_CONNECTIONS](https://docs.exasol.com/db/latest/sql_references/system_tables/metadata/exa_dba_connections.htm), and [Exasol adapter connection types](https://github.com/exasol/exasol-virtual-schema/blob/main/doc/dialects/exasol.md#choosing-the-type-of-connection).

### 4. Find corresponding statements on database B

Use either of the following searches on the source database. The refined search helps when database A sends many queries to B.

#### Option 1: Search by client, account, and time window

Run on **database B**:

```sql
SELECT
    a.SESSION_ID,
    a.STMT_ID,
    s.USER_NAME,
    s.HOST,
    a.START_TIME,
    a.STOP_TIME,
    a.DURATION,
    a.CPU,
    a.SQL_TEXT
FROM EXA_DBA_AUDIT_SQL a
JOIN EXA_DBA_AUDIT_SESSIONS s
  ON s.SESSION_ID = a.SESSION_ID
WHERE s.HOST IN ('192.0.2.10')
  AND s.USER_NAME = 'VS_READER'
  AND a.START_TIME < TIMESTAMP '2026-12-15 11:24:00'
  AND a.STOP_TIME  > TIMESTAMP '2026-12-15 09:19:00'
ORDER BY a.START_TIME, a.SESSION_ID, a.STMT_ID;
```

**`HOST` is the connecting client's address as observed by B.** Here it is A's outbound address, `192.0.2.10`. The source endpoint `198.51.100.20` belongs in the connection definition. For a cluster or a connection through NAT, include all observed client addresses; if unknown, start with account and time filters and inspect the returned `HOST` values.

The timestamp predicates select statements whose execution intervals overlap the window, including statements that started before it. This search returns candidate statements from that client and account; verify the SQL and timing against each execution on A.

Reference: [EXA_DBA_AUDIT_SESSIONS](https://docs.exasol.com/db/latest/sql_references/system_tables/statistical/exa_dba_audit_sessions.htm).

#### Option 2: Refine the search using the generated source SQL

First run `EXPLAIN VIRTUAL` on **database A**, using the complete original query:

```sql
SELECT
    PUSHDOWN_ID,
    PUSHDOWN_INVOLVED_TABLES,
    PUSHDOWN_SQL
FROM (
    EXPLAIN VIRTUAL
    SELECT *
    FROM REPORTING.V_ORDER_OVERVIEW
    WHERE BRANCH_ID IN ('BR101', 'BR205')
);
```

This explains the virtual access without executing the data query. `PUSHDOWN_SQL` commonly contains an `IMPORT` wrapper with the source SQL inside its `STATEMENT` string. Extract the source SQL for comparison with B's audit records.

For illustration, the example plan produces two source statements, simplified here:

```sql
SELECT ORDER_ID, ORDER_STATUS, BRANCH_ID
FROM SOURCE_APP.ACTIVE_ORDERS
WHERE BRANCH_ID IN ('BR101', 'BR205');

SELECT ORDER_ID, ORDER_STATUS, BRANCH_ID
FROM SOURCE_APP.ARCHIVED_ORDERS
WHERE BRANCH_ID IN ('BR101', 'BR205');
```

The actual number of pushdowns, quoting, and SQL structure depend on the adapter and plan. An explanation generated later can differ from the plan used during the incident.

Run this refined search on **database B**, using distinctive fragments from the actual source SQL:

```sql
SELECT
    a.SESSION_ID,
    a.STMT_ID,
    a.START_TIME,
    a.STOP_TIME,
    a.DURATION,
    a.CPU,
    a.SQL_TEXT
FROM EXA_DBA_AUDIT_SQL a
JOIN EXA_DBA_AUDIT_SESSIONS s
  ON s.SESSION_ID = a.SESSION_ID
WHERE s.HOST IN ('192.0.2.10')
  AND s.USER_NAME = 'VS_READER'
  AND a.START_TIME < TIMESTAMP '2026-12-15 11:24:00'
  AND a.STOP_TIME  > TIMESTAMP '2026-12-15 09:19:00'
  AND (
      INSTR(UPPER(a.SQL_TEXT), 'SOURCE_APP.ACTIVE_ORDERS') > 0
      OR
      INSTR(UPPER(a.SQL_TEXT), 'SOURCE_APP.ARCHIVED_ORDERS') > 0
  )
ORDER BY a.START_TIME, a.SESSION_ID, a.STMT_ID;
```

Use **`OR`** because each source statement may reference only one of the two tables. Requiring both fragments with `AND` would miss these separate statements. Adapt the fragments to the actual SQL, including identifier quoting; if matching fails, inspect the broader search results first.

Reference: [EXPLAIN VIRTUAL](https://docs.exasol.com/db/latest/sql/explain_virtual.htm).

### 5. Compare the source-side runtimes

Simplified results on **database B**; the source table is abbreviated from `SQL_TEXT`:

| SESSION_ID | STMT_ID | START_TIME | Source table | DURATION (s) | CPU (%) |
| --- | --- | --- | --- | ---: | ---: |
| 1902000000000000001 | 1 | 2026-12-15 09:20:02 | ACTIVE_ORDERS | 8.000 | 1.5 |
| 1902000000000000001 | 2 | 2026-12-15 09:20:10 | ARCHIVED_ORDERS | 1484.000 | 2.5 |
| 1902000000000000002 | 1 | 2026-12-15 11:20:02 | ACTIVE_ORDERS | 8.000 | 1.5 |
| 1902000000000000002 | 2 | 2026-12-15 11:20:10 | ARCHIVED_ORDERS | 164.000 | 32.0 |

During A's 1500-second execution, the matching archived-orders statement on B takes 1484 seconds. During A's 180-second execution, that source statement takes 164 seconds. The source operation is therefore the next investigation target.

Session and statement IDs belong to their respective databases; do not join A's IDs directly to B's IDs. Correlate using source SQL, account, client address, and overlapping times. Multiple pushdowns may run concurrently, so adding their durations does not necessarily reproduce A's runtime.

## Resolution and further investigation

The example shows a corresponding slow source operation, but audit timing alone does not distinguish expensive source execution, queuing, blocking, or delays during data delivery.

| Finding | Next action |
| --- | --- |
| A matching source statement is also slow on B | Check B's statement activity, plan, concurrent workload, temporary memory, and storage I/O during that interval. |
| Source statements are quick, but A remains slow | Check adapter activity, transfer throughput, result volume, and remaining processing on A. |
| No matching source statements are found | Verify the actual data connection, source account, client addresses, time zones, audit availability, and SQL matching fragments. |

Use session observations, monitoring, and profiling to confirm the bottleneck before applying a remedy. Recent database growth is relevant context, but does not by itself establish the cause of an individual slowdown.

After the change, repeat the original query through database A and compare the corresponding executions on both databases. If escalating to Exasol Support, include the original SQL, view definitions, `EXPLAIN VIRTUAL` output, versions, incident time zone, and matching audit records from A and B.

## References

- [Virtual schemas](https://docs.exasol.com/db/latest/database_concepts/virtual_schemas.htm)
- [How virtual schemas work](https://docs.exasol.com/db/latest/database_concepts/virtual_schema/how_it_works.htm)
- [Virtual schema user guide](https://docs.exasol.com/db/latest/database_concepts/virtual_schema/user_guide.htm)
- [EXPLAIN VIRTUAL](https://docs.exasol.com/db/latest/sql/explain_virtual.htm)

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
