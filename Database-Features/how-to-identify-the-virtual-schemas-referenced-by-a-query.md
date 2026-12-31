# How to Identify the Virtual Schemas Referenced by a Query

## Summary

A query can reference virtual tables directly or through nested views. To identify these dependencies, inspect the query through an existing view or a helper view, then join `EXA_DBA_DEPENDENCIES_RECURSIVE` to `EXA_DBA_VIRTUAL_SCHEMAS`.

The result lists the virtual schemas and virtual tables recorded in the view's dependencies.

## Problem

A reporting query references an ordinary view, so its SQL text does not show whether external data sources are involved. Opening the first view definition may reveal more views, making it difficult to identify every underlying virtual schema manually.

You need to establish whether the query has recorded virtual schema dependencies and, if so, which schemas and tables are involved.

## Prerequisites

Run the SQL on the Exasol database where the original query is submitted.

- `SELECT ANY DICTIONARY` is required for the DBA system tables used below.
- Creating a helper view requires the appropriate view-creation privileges. The view owner must have `SELECT` access to the referenced objects.
- Use fully qualified object names, or preserve the original query's scope schema when resolving unqualified names.

All example names and filter values are synthetic.

## Procedure

### 1. Choose an existing view or create a helper view

If you want the dependencies of an existing view, use its schema and name directly in step 2. For example, use `REPORTING.V_ORDER_OVERVIEW`. You can skip creating and dropping the helper view.

To inspect a complete `SELECT`, including a query that references several views or tables, store that statement in a helper view:

```sql
CREATE VIEW REPORTING.V_DIAG_ORDER_OVERVIEW AS
SELECT *
FROM REPORTING.V_ORDER_OVERVIEW
WHERE BRANCH_ID IN ('BR101', 'BR205');
```

Replace the example `SELECT` with the affected statement. Choose an unused helper name and create it without `FORCE` so Exasol compiles the definition. Supply unique column aliases if the query would otherwise produce duplicate or unnamed view columns.

### 2. Find the referenced virtual schemas and tables

```sql
SELECT DISTINCT
    v.SCHEMA_NAME AS VIRTUAL_SCHEMA,
    d.REFERENCED_OBJECT_NAME AS VIRTUAL_TABLE
FROM EXA_DBA_DEPENDENCIES_RECURSIVE d
JOIN EXA_DBA_VIRTUAL_SCHEMAS v
  ON v.SCHEMA_NAME = d.REFERENCED_OBJECT_SCHEMA
WHERE d.OBJECT_SCHEMA = 'REPORTING'
  AND d.OBJECT_NAME = 'V_DIAG_ORDER_OVERVIEW'
  AND d.OBJECT_TYPE = 'VIEW'
ORDER BY VIRTUAL_SCHEMA, VIRTUAL_TABLE;
```

Example result:

| VIRTUAL_SCHEMA | VIRTUAL_TABLE |
| --- | --- |
| VS_SOURCE | ACTIVE_ORDERS |
| VS_SOURCE | ARCHIVED_ORDERS |

The reporting query has recorded dependencies on two virtual tables in `VS_SOURCE`. The join checks each referenced object's schema against the catalog of virtual schemas; the recursive dependency table includes references reached through intermediate views.

For one row per virtual schema, use this variation:

```sql
SELECT DISTINCT
    v.SCHEMA_NAME AS VIRTUAL_SCHEMA
FROM EXA_DBA_DEPENDENCIES_RECURSIVE d
JOIN EXA_DBA_VIRTUAL_SCHEMAS v
  ON v.SCHEMA_NAME = d.REFERENCED_OBJECT_SCHEMA
WHERE d.OBJECT_SCHEMA = 'REPORTING'
  AND d.OBJECT_NAME = 'V_DIAG_ORDER_OVERVIEW'
  AND d.OBJECT_TYPE = 'VIEW'
ORDER BY VIRTUAL_SCHEMA;
```

In this example, the schema-only result contains one row: `VS_SOURCE`.

### 3. Remove the helper view

If you created the helper view in step 1, remove it after collecting its dependencies:

```sql
DROP VIEW REPORTING.V_DIAG_ORDER_OVERVIEW;
```

## Interpretation and limitations

| System table | Dependencies included |
| --- | --- |
| `EXA_DBA_DEPENDENCIES` | Direct references between schema objects |
| `EXA_DBA_DEPENDENCIES_RECURSIVE` | Direct and indirect references, including through nested views |

- Returned rows identify virtual schema dependencies recorded for the selected view.
- An empty result means no matching dependencies were found. Check the selected view name, view validity, and the limitations below before concluding that no virtual schema is involved.
- The result covers the current Exasol database. It does not recursively inspect view definitions inside external source databases.
- Changed views that have not been accessed again can be absent from the recursive dependency table. Read the affected views to trigger recompilation, then repeat the lookup.
- Dependencies between scripts cannot be determined through these tables.
- Accessing the recursive dependency table reads all database objects.
- Object dependencies do not prove that every referenced object contributes work to a particular execution. Use `EXPLAIN VIRTUAL` on the original query to inspect the generated pushdowns.

For an investigation of variable query runtimes across databases, continue with **Database A Is Slow: Tracing a Query Through a Virtual Schema to Database B**.

## References

- [CREATE VIEW](https://docs.exasol.com/db/latest/sql/create_view.htm)
- [EXA_DBA_DEPENDENCIES](https://docs.exasol.com/db/latest/sql_references/system_tables/metadata/exa_dba_dependencies.htm)
- [EXA_DBA_DEPENDENCIES_RECURSIVE](https://docs.exasol.com/db/latest/sql_references/system_tables/metadata/exa_dba_dependencies_recursive.htm)
- [EXA_DBA_VIRTUAL_SCHEMAS](https://docs.exasol.com/db/latest/sql_references/system_tables/metadata/exa_dba_virtual_schemas.htm)
- [EXPLAIN VIRTUAL](https://docs.exasol.com/db/latest/sql/explain_virtual.htm)

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
