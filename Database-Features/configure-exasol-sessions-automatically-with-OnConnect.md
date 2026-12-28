# Configure Exasol sessions automatically with OnConnect

## Problem

A reporting tool such as MicroStrategy should apply specific Exasol session settings before executing its SQL. For example, each session should have a custom TEMP DB RAM limit, or queries should use the legacy join optimizer.

Executing the setup SQL in a separate SQL client does not configure the reporting tool's sessions.

## Solution

Configure the Exasol driver's `OnConnect` connection property. The driver executes the specified SQL immediately after establishing a database connection, before returning the connection to the application. If that SQL fails, the connection attempt fails.

Use the property spelling documented for the driver:

| Driver documentation | Property | Availability |
| --- | --- | --- |
| [Exasol ODBC driver](https://docs.exasol.com/db/latest/connect_exasol/drivers/odbc.htm) | `ONCONNECT` | Introduced in [ODBC 24.1.0](https://docs.exasol.com/db/latest/changelogs/18894.htm) |
| [Exasol JDBC driver](https://docs.exasol.com/db/latest/connect_exasol/drivers/jdbc.htm) | `onconnect` | Introduced in [JDBC 24.1.0](https://docs.exasol.com/db/latest/changelogs/18895.htm) |
| [Exasol ADO.NET data provider](https://docs.exasol.com/db/latest/connect_exasol/drivers/ado_net.htm) | `onconnect` | Introduced in [ADO.NET 24.2.0](https://docs.exasol.com/db/latest/changelogs/22146.htm) |

JDBC property names are case sensitive. Check the driver actually loaded by the application, including any bundled driver.

For ODBC and JDBC, `OnConnect` accepts a single SQL statement. Omit the SQL terminator from the property value: semicolons separate connection properties. Use either initialization example below.

## Example 1: Setting a custom TEMP DB RAM limit per session

Limit the TEMP DB RAM used by each MicroStrategy session, for example when an unintended cross join produces large intermediate results:

```sql
ALTER SESSION SET SESSION_TEMP_DB_RAM_LIMIT = '5G';
```

Use `SESSION_TEMP_DB_RAM_LIMIT` for an individual session. `TEMP_DB_RAM_LIMIT` controls the total usage across all sessions and can only be changed using `ALTER SYSTEM`. A value without a unit is interpreted as megabytes, not bytes; use an explicit unit such as `'5G'`. See [ALTER SESSION: memory limits](https://docs.exasol.com/db/latest/sql/alter_session.htm).

Configure that statement as the `OnConnect` value. The following examples show the connection details and initialization property; keep your existing authentication and TLS configuration.

**ODBC using an existing DSN:**

```text
DSN=EXASOL_REPORTING;ONCONNECT=ALTER SESSION SET SESSION_TEMP_DB_RAM_LIMIT = '5G'
```

**JDBC:**

```text
jdbc:exa:exadb.example.com:8563;onconnect=ALTER SESSION SET SESSION_TEMP_DB_RAM_LIMIT = '5G'
```

**ADO.NET:**

```text
Server=exadb.example.com;Port=8563;onconnect=ALTER SESSION SET SESSION_TEMP_DB_RAM_LIMIT = '5G'
```

If the limit is exceeded, Exasol can abort the query or terminate the session. Each session has its own limit; multiple sessions can together consume more TEMP DB RAM. The value `'5G'` is an example and should be sized for the workload. See [Resource Manager: memory limits](https://docs.exasol.com/db/latest/database_concepts/resource_manager.htm).

## Example 2: Use the legacy join optimizer

The SQL statement for the current session is:

```sql
CONTROL SET JOIN OPTIMIZER LEGACY;
```

As an alternative to the memory-limit initializer, configure the optimizer initializer:

**ODBC using an existing DSN:**

```text
DSN=EXASOL_REPORTING;ONCONNECT=CONTROL SET JOIN OPTIMIZER LEGACY
```

**JDBC:**

```text
jdbc:exa:exadb.example.com:8563;onconnect=CONTROL SET JOIN OPTIMIZER LEGACY
```

**ADO.NET:**

```text
Server=exadb.example.com;Port=8563;onconnect=CONTROL SET JOIN OPTIMIZER LEGACY
```

This changes the join optimizer for that session. The `LEGACY` syntax shown here is documented for Exasol 8 and later. 
See [Join optimizer settings](https://docs.exasol.com/db/latest/changelogs/12517.htm). On database versions supporting [optimizer query prefixes](https://docs.exasol.com/db/latest/changelogs/27990.htm), an explicit prefix can override the session's optimizer selection for an individual query.

`OnConnect` provides session initialization. Applications can change settings later in the session. To remove the initialization, remove the added properties from the connection configuration and recreate the affected connections.

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
