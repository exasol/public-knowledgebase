# Find slow SQL patterns in views with the View Performance Analyzer

## Problem

Experience from many upgrades from version 7 to 2025.1.x and higher, and from many migrations to Exasol, shows: views that are kept unchanged usually still work, but a one-time check and a few small changes can make an already very fast database even faster.

Check your views if one of the following points applies to you:

- **You have used Exasol since version 6 or 7.** Your views can contain constructs that were recommended at that time to make queries faster, for example `ORDER BY FALSE` to force a materialization. The optimizer and the query compiler of the releases 2025.1.x and higher are designed for maximum performance. Such a workaround is often no longer needed and can even make queries slower.
- **You have migrated to Exasol from another database.** Views that were copied 1:1 from Oracle, SQL Server, Teradata, or another database may run in Exasol, but this does not mean that they are written in the best way for Exasol.
- **Your developers write their own views.** Views are often written by many people over many years. A slow view may go unnoticed as long as it returns the correct results, even though it can slow down every query that uses it.
- **Queries that use your views are slow or need a lot of TEMP DB RAM**, and you do not know where to start.

## Solution

Use the [View Performance Analyzer](https://github.com/exasol/exa-toolbox/tree/master/view_performance_analyzer). We developed it for exactly this purpose: it checks the text of all views in your database for SQL patterns that can make queries slow. For every finding, it shows the place in the view, the reason, and a proposed solution.

The effort is small: it is a single SELECT statement for Exasol releases 2025.1.x and higher. It reads only the view definitions in the system tables, not your data, and it changes nothing. Every query that uses an improved view can benefit from it.

### Disclaimer

**IMPORTANT: THIS TOOL IS ONLY AN AID! EXASOL GIVES NO WARRANTY OF ANY KIND! YOU MUST TEST EVERY CHANGE YOURSELF BEFORE YOU USE IT IN PRODUCTION!**

- Exasol gives no warranty and accepts no liability, neither for the scripts, their results, and their recommendations, nor for wrong query results or wrong data caused by changed views or insufficient tests.
- If you change a view or rewrite a query, you must test it thoroughly yourself and check that the results are still correct for your business. Only then use it in production.
- The analyzer can miss problems, and it can report places that are not a problem (false positives). There is no guarantee that it finds everything or that every finding is a real problem.

### Step 1: Run the analyzer

1. Open [view_performance_analyzer.sql](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/view_performance_analyzer.sql) on GitHub, use the button **Download raw file**, and open the downloaded file in your SQL client.
2. Set your SQL client to show all rows. Many clients show only the first rows, DBeaver for example only 200.
3. Run the file as SYS, or as a user with the system privilege `SELECT ANY DICTIONARY`. It checks all views in the database. In a large database, this can take a few minutes.

### Step 2: Read the result

The result contains one row per place, and the most important rows come first. For example, take this view:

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

Start with the rows that have the severity `0 START HERE`, if there are any: these are critical findings in views that at least 3 other views use, directly or through other views. One change there can make many queries faster. Then go on with severity 1.

The analyzer looks for the following patterns:

| Severity | Finding | Pattern in the view |
| --- | --- | --- |
| 1 CRITICAL | ORDER BY | The view or a subselect in it is sorted. If the order was intended, for example for a report, put the `ORDER BY` into the query of the report instead: a query on the view can return the rows in another order. |
| 1 CRITICAL | ORDER BY FALSE | Old trick that usually makes Exasol store the complete result first. |
| 1 CRITICAL | JOIN WITHOUT EQUALITY | No equality like `A.X = B.Y` that is true for every match, for example only a range or an OR. |
| 2 HIGH | JOIN ON EXPRESSION | Function or calculation in the join condition, for example `UPPER(A.X) = UPPER(B.X)`. |
| 2 HIGH | CORRELATED SUBSELECT | Subselect that returns one value and depends on the current row of the outer query. |
| 2 HIGH | ANALYTIC FUNCTION | Function with `OVER (...)`, for example `ROW_NUMBER`. |
| 2 HIGH | SELECT DISTINCT | Removes duplicate rows. |
| 2 HIGH | UNION INSTEAD OF UNION ALL | `UNION` removes duplicate rows, too. |
| 2 HIGH | INTERSECT OR MINUS OR EXCEPT | Compares two complete results. |
| 2 HIGH | LIMIT OR ROWNUM | Limits the number of rows inside the view. |
| 2 HIGH | FULL OUTER JOIN | Usually joins both tables completely before filters of the query are applied. |
| 2 HIGH | IMPORT | Loads the external data again in every query that uses the view. |
| 3 CHECK | MORE THAN 4 UNION ALL BRANCHES | With 5 or more branches, Exasol usually does not move joins into the branches. |
| 3 CHECK | CROSS JOIN | There is no condition between the tables, subselects or WITH parts. |
| 3 CHECK | JOIN WITH USING | Join written with `USING (X)` instead of `ON A.X = B.X`. |
| 3 CHECK | FUNCTION ON FILTER COLUMN | Function or calculation in a filter, for example `WHERE YEAR(ORDER_DATE) = 2026`. |
| 3 CHECK | LARGE OR INEXACT DATA TYPE | For example `DOUBLE`, `VARCHAR(2000000)`, or `DECIMAL` with more than 18 digits. |

Some patterns are necessary for the correct result. Findings with severity 3 can be fine, so look at them if the view is slow.

The analyzer reads only the text of the views. It cannot find a join between different data types, for example `DECIMAL` and `VARCHAR`, which can be slow as well, see [Best practice: Datatypes and Joins](best-practice-datatypes-and-joins.md).

The [README of the analyzer](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/README.md) contains examples of better join conditions.

### Step 4: Change a view

Before you change a view, save its definition from the column `VIEW_TEXT` of `SYS.EXA_DBA_VIEWS` (make sure that your SQL client does not cut long texts), and check the following points, even if `NAME_CHECK` and `SCHEMA_CHECK` are empty:

- **CHANGE THE VIEW WHERE IT COMES FROM!** In many cases, views are not created by hand with a SQL client directly in the Exasol database, but by an ETL tool, a workflow or data warehouse automation tool, or your own scripts and pipelines. If you change such a view only in the database, the next run creates the old version again and overwrites your change. Always change the view at its source, in the tool or in the file that contains its SQL text.
- **THE TEXT OF A VIEW CAN CONTAIN AN OLD NAME!** After `RENAME VIEW` or `RENAME SCHEMA`, the view has a new name, but its text still shows the old name after `CREATE VIEW`. After `RENAME SCHEMA`, the old schema name can also be in front of the tables: replace it there, too. If you run the old text, you create a second view or replace a different view, and the slow view stays as it is. Always compare the name after `CREATE VIEW` with `VIEW_SCHEMA` and `VIEW_NAME` first. The analyzer shows the correct beginning of the statement up to the view name in the column `NAME_CHECK`. Keep everything after it, for example a list of columns.
- **THE TEXT OF A VIEW CAN CONTAIN NAMES WITHOUT A SCHEMA!** If you run this text while a different schema is open, you create the view in the wrong schema, or the view reads the tables of the wrong schema. Always write the schema in front of the view name, all tables, and your own functions (UDFs), but not in front of names that are defined in a `WITH` part. The analyzer shows the view name and the tables in the column `SCHEMA_CHECK`, but not the functions.
- **`CREATE OR REPLACE VIEW` REMOVES ALL PRIVILEGES GRANTED ON THE VIEW!** Save the privileges before the change, and grant them again afterwards. The [README of the analyzer](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/README.md#before-you-change-a-view) contains a query that returns the `GRANT` statements.

Test the new version before you replace the view. Create it under a different name, for example `CREATE VIEW SALES.V_CUSTOMER_ORDERS_TEST AS ...`, and run the queries that really use the view with the old and with the new version:

- Compare the result, the run time, and the memory usage (TEMP DB RAM) with the old view.
- Run `ALTER SESSION SET QUERY_CACHE = 'OFF';` before the test. Otherwise, Exasol can return the stored result of an earlier run, and a slow view looks fast.
- Run each version several times. The first run can be slower, because Exasol creates an index.
- A change can make one query faster and another one slower.

Replace the old view only if the result is still correct and the new version is better. Then drop the test view.

If you go back to the old definition, use the correct names there, too, and grant the privileges again.

To test an old `ORDER BY FALSE`, remove it and compare. Keep it only if your test proves that it still helps.

### Step 5: Check that the views work

The analyzer checks only the text of a view, not whether the view can be executed. Run [find_broken_views.sql](https://github.com/exasol/exa-toolbox/blob/master/view_performance_analyzer/find_broken_views.sql) before and after your changes. It helps you to find views that do not work, for example because a table or a column is missing. The README describes the steps.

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
