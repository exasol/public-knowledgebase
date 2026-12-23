# Find SQL patterns that can slow down views with the View Performance Analyzer

## Problem

Experience from many upgrades from version 7 to 2025.1.x and later, and from many migrations to Exasol, shows: views that are kept unchanged usually still work, but a one-time check and a few small changes can make an already very fast database even faster.

Check your views if any of the following applies to you:

- **You have used Exasol since version 6 or 7.** Your views may contain constructs that were recommended at the time to improve query performance, such as `ORDER BY FALSE` to force materialization. The optimizer and query compiler in releases 2025.1.x and later are designed for maximum performance. Such workarounds are often no longer needed and may even slow down queries.
- **You have migrated to Exasol from another database.** Views copied directly from Oracle, SQL Server, Teradata, or another database may run in Exasol, but they may not be written in the best way for Exasol.
- **Your developers write their own views.** Views are often written by many people over many years. A slow view may go unnoticed as long as it returns the correct results, even though it can slow down every query that uses it.
- **Queries that use your views are slow or need a lot of TEMP DB RAM**, and you do not know where to start.

## Solution

Use the [View Performance Analyzer](https://github.com/exasol/exa-toolbox/tree/master/view_performance_analyzer). We developed it for this purpose: it checks the definitions of all views in your database for SQL patterns that can slow down queries. For each finding, it shows the location in the view, an explanation, and a suggested solution.

Running the analyzer requires little effort: it consists of a single `SELECT` statement for Exasol releases 2025.1.x and later. It reads only the view definitions in the system tables, not your data, and makes no changes. Every query that uses an improved view can benefit from it.

### Disclaimer

**IMPORTANT: THIS TOOL IS PROVIDED AS AN AID ONLY! EXASOL PROVIDES NO WARRANTY OF ANY KIND! YOU MUST TEST EVERY CHANGE YOURSELF BEFORE USING IT IN PRODUCTION!**

- Exasol gives no warranty and accepts no liability, neither for the scripts, their results, and their recommendations, nor for wrong query results or wrong data caused by changed views or insufficient tests.
- If you change a view or rewrite a query, you must test it thoroughly and verify that the results are still correct for your business requirements before using it in production.
- The analyzer may miss problems or report findings that are not actual problems (false positives). There is no guarantee that it identifies every problem or that every finding indicates a real problem.

### Step 1: Run the analyzer

1. Open [view_performance_analyzer.sql](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/view_performance_analyzer.sql) on GitHub, click **Download raw file**, and open the downloaded file in your SQL client.
2. Set your SQL client to display all rows. Many clients initially display only a limited number of rows; for example, DBeaver may show only 200.
3. Run the statement as SYS or as a user with the system privilege `SELECT ANY DICTIONARY`. It checks all views in the database. In a large database, this may take a few minutes.

### Step 2: Read the result

The result contains one row per finding location, and the most important rows come first. For example, take this view:

```sql
CREATE VIEW SALES.V_CUSTOMER_ORDERS AS
SELECT DISTINCT C.NAME, O.ORDER_DATE, O.AMOUNT
FROM (SELECT * FROM SALES.ORDERS WHERE STATUS = 1 ORDER BY FALSE) O
JOIN SALES.CUSTOMERS C ON O.CUSTOMER_ID = C.ID OR O.EMAIL = C.EMAIL
WHERE YEAR(O.ORDER_DATE) = 2026;
```

The analyzer returns four rows for it:

| SEVERITY | FINDING | PLACE | FOUND_TEXT (shortened) |
| --- | --- | --- | --- |
| 1 CRITICAL | JOIN WITHOUT EQUALITY | 1 of 1 | `JOIN SALES.CUSTOMERS C ON O.CUSTOMER_ID=C.ID OR O.EMAIL=C.EMAIL` |
| 1 CRITICAL | ORDER BY FALSE | 1 of 1 | `ORDER BY FALSE) O JOIN SALES.CUSTOMERS C` |
| 2 HIGH | SELECT DISTINCT | 1 of 1 | `SELECT DISTINCT C.NAME,O.ORDER_DATE,O.AMOUNT FROM (...) O` |
| 3 CHECK | FUNCTION ON FILTER COLUMN | 1 of 1 | `YEAR(O.ORDER_DATE)=2026` |

The other columns show the view (`VIEW_SCHEMA`, `VIEW_NAME`), the number of other views that use it (`USED_IN_VIEWS`), the reason (`WHY_IT_IS_SLOW`), and a proposal (`SOLUTION`). The last two columns, `NAME_CHECK` and `SCHEMA_CHECK`, are only filled if the text of the view contains an old name or names without a schema. They show the correct beginning of the statement up to the view name, and the tables that need a schema, see step 4.

Every row is only a candidate. Whether a change helps depends on your data and your queries, and only a test can show it.

### Step 3: Check the findings

Start with any rows marked `0 START HERE`. These are critical findings in views used by at least three other views, either directly or through other views. A single change here may improve many queries. Then review the findings with severity 1.

The analyzer looks for the following patterns:

| Severity | Finding | Pattern in the view |
| --- | --- | --- |
| 1 CRITICAL | ORDER BY | The view or a subselect in it is sorted. If the order was intended, for example for a report, put the `ORDER BY` into the query of the report instead: a query on the view can return the rows in another order. |
| 1 CRITICAL | ORDER BY FALSE | Old trick that usually makes Exasol store the complete result first. |
| 1 CRITICAL | JOIN WITHOUT EQUALITY | No equality condition such as `A.X = B.Y` holds for every match, for example when the join uses only a range condition or an OR condition. |
| 2 HIGH | JOIN ON EXPRESSION | Function or calculation in the join condition, for example `UPPER(A.X) = UPPER(B.X)`. |
| 2 HIGH | CORRELATED SUBSELECT | Subselect that returns one value and depends on the current row of the outer query. |
| 2 HIGH | ANALYTIC FUNCTION | A function with `OVER (...)`, for example `ROW_NUMBER`. |
| 2 HIGH | SELECT DISTINCT | Removes duplicate rows. |
| 2 HIGH | UNION INSTEAD OF UNION ALL | `UNION` also removes duplicate rows. |
| 2 HIGH | INTERSECT OR MINUS OR EXCEPT | Compares two complete results. |
| 2 HIGH | LIMIT OR ROWNUM | Limits the number of rows inside the view. |
| 2 HIGH | FULL OUTER JOIN | Usually joins both tables in full before applying filters from the query. |
| 2 HIGH | IMPORT | Reloads external data for every query that uses the view. |
| 3 CHECK | MORE THAN 4 UNION ALL BRANCHES | With five or more branches, Exasol usually does not push joins into the individual branches. |
| 3 CHECK | CROSS JOIN | There is no join condition between the tables, subqueries, or parts defined in a `WITH` clause. |
| 3 CHECK | JOIN WITH USING | A join written with `USING (X)` instead of `ON A.X = B.X`. |
| 3 CHECK | FUNCTION ON FILTER COLUMN | A function or calculation in a filter, for example `WHERE YEAR(ORDER_DATE) = 2026`. |
| 3 CHECK | LARGE OR INEXACT DATA TYPE | For example, `DOUBLE`, `VARCHAR(2000000)`, or `DECIMAL` with more than 18 digits. |

Some patterns are necessary to produce the correct result. Findings with severity 3 may be harmless, so review them if the view is slow.

The analyzer reads only view definitions. It cannot detect joins between columns with different data types, such as `DECIMAL` and `VARCHAR`, which may also hurt performance. See [Best practice: Datatypes and Joins](best-practice-datatypes-and-joins.md).

The [analyzer README](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/README.md) contains examples of better join conditions.

### Step 4: Change a view

Before changing a view, save its definition from the `VIEW_TEXT` column in `SYS.EXA_DBA_VIEWS`. Make sure your SQL client does not truncate long text. Check the following points even if `NAME_CHECK` and `SCHEMA_CHECK` are empty:

- **CHANGE THE VIEW AT ITS SOURCE!** Views are often created by an ETL tool, a workflow or data warehouse automation tool, or your own scripts and pipelines. If you change such a view only in the database, the next run may recreate the old version and overwrite your changes. Always update the view definition in the originating tool or file.
- **A VIEW DEFINITION CAN CONTAIN AN OLD NAME!** After `RENAME VIEW` or `RENAME SCHEMA`, the view has a new name, but its definition still shows the old name after `CREATE VIEW`. After `RENAME SCHEMA`, table references may also contain the old schema name: replace it there, too. Running the old definition may create a second view or replace a different view, leaving the view you intended to improve unchanged. Always compare the name after `CREATE VIEW` with `VIEW_SCHEMA` and `VIEW_NAME` first. The analyzer shows the correct statement prefix up to the view name in `NAME_CHECK`. Preserve everything after the view name, such as a column list.
- **A VIEW DEFINITION CAN CONTAIN NAMES WITHOUT A SCHEMA!** If you run this definition while a different schema is open, you may create the view in the wrong schema or cause it to reference tables in the wrong schema. Always qualify the view name, table names, and user-defined function (UDF) names with their schemas. Do not add a schema to names defined in a `WITH` clause. The analyzer lists the view name and relevant tables in `SCHEMA_CHECK`, but does not check functions.
- **`CREATE OR REPLACE VIEW` REMOVES ALL PRIVILEGES GRANTED ON THE VIEW!** Save the existing privileges before making changes and grant them again afterwards. The [analyzer README](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/README.md#before-you-change-a-view) contains a query that returns the `GRANT` statements.

Test the new version before replacing the view. Create it under a different name, for example `CREATE VIEW SALES.V_CUSTOMER_ORDERS_TEST AS ...`, and run the queries that actually use the view against both versions:

- Compare the results, runtime, and memory usage (TEMP DB RAM) of both versions.
- Run `ALTER SESSION SET QUERY_CACHE = 'OFF';` before testing. Otherwise, Exasol may return a cached result from an earlier run, making a slow view appear fast.
- Run each version several times. The first run may be slower because Exasol creates an index.
- A change may make one query faster and another slower.

Replace the original view only after confirming that the results are still correct and performance has improved. Then drop the test view.

If you revert to the old definition, use the correct names there, too, and grant the privileges again.

To evaluate an existing `ORDER BY FALSE` workaround, remove it from the test version and compare performance. Keep it only if your tests confirm that it still helps.

### Step 5: Check that the views work

The analyzer inspects view definitions; it does not check whether the views can be executed. Run [find_broken_views.sql](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/find_broken_views.sql) before and after your changes. It helps you find views that do not work, for example because a table or column is missing. The README explains how to run it.

## Additional References

- GitHub: [View Performance Analyzer in the Exasol Toolbox](https://github.com/exasol/exa-toolbox/tree/master/view_performance_analyzer)
- Documentation: [Performance best practices](https://docs.exasol.com/db/latest/performance/best_practices.htm)
- Documentation: [Profiling](https://docs.exasol.com/db/latest/performance/profiling.htm)
- Knowledge Base: [Best practice: Datatypes and Joins](best-practice-datatypes-and-joins.md)
- Knowledge Base: [UNION ALL optimization](union-all-optimization.md)
- Knowledge Base: [What is "Union all join inversion"?](what-is-union-all-join-inversion.md)
- Knowledge Base: [How to Find Invalid Views](how-to-find-invalid-views.md)
- Knowledge Base: [Users Losing Access to Re-Created Views](users-losing-access-to-recreated-views.md)

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
