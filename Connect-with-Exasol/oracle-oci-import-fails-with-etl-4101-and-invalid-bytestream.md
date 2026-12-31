# Oracle OCI Import Fails with ETL-4101 and Invalid Bytestream

## Problem

An import from Oracle using the native OCI connection (`FROM ORA`) fails with an error such as:

```text
ETL-4101: Inserting data failed with error
'data exception - Invalid bytestream in write of column ERROR_TABLE.CSV_DATA'
```

The statement uses an error table and may fail even with `REJECT LIMIT UNLIMITED`:

```sql
IMPORT INTO test.t2 (c2)
FROM ORA AT OCI_ORACLE
STATEMENT 'SELECT c2 FROM zg_test'
ERRORS INTO test.error_table (CURRENT_TIMESTAMP)
REJECT LIMIT UNLIMITED;
```

The example below concerns malformed Oracle `VARCHAR2` data in a database using `AL32UTF8`. Umlauts are valid UTF-8 characters; the problem is an invalid byte sequence representing the text.

## Cause

In the reported example, the intended text contains the word `für`, but Oracle stores its bytes as:

```text
66 FC 72
```

The byte `FC` represents `ü` in ISO-8859-1 and Windows-1252. It is not valid in UTF-8. For an Oracle database using `AL32UTF8`, the expected bytes are:

```text
66 C3 BC 72
```

| Encoding | Bytes representing `ü` |
| --- | --- |
| ISO-8859-1, Oracle name `WE8ISO8859P1` | `FC` |
| Windows-1252, Oracle name `WE8MSWIN1252` | `FC` |
| UTF-8, Oracle name `AL32UTF8` | `C3 BC` |

The dump confirms malformed UTF-8 in this example. The byte `FC` alone does not identify which legacy encoding originally produced the data.

When Exasol attempts to record the rejected row, the invalid bytes also reach the error table's UTF-8 `CSV_DATA` column. Writing that error record can itself fail. An unlimited reject limit does not prevent this failure in error logging. Exasol documents this behavior in [changelog 32688](https://docs.exasol.com/db/latest/changelogs/32688.htm).

## Resolution

### Check the Exasol version

The [Exasol 2025.1.17 release notes](https://docs.exasol.com/db/latest/release_notes_db/2025.1.17.htm) list a fix for changelog 32688. For an affected installation, use a supported release containing this fix.

The fix addresses writing invalid source data to the error table. It does not repair the Oracle source values or recover the intended characters. Check rejected rows and imported row counts after upgrading.

### Confirm the source bytes and original encoding

Run the following queries in Oracle, adapting the table, column, and row filter:

```sql
SELECT value
FROM nls_database_parameters
WHERE parameter = 'NLS_CHARACTERSET';

SELECT
    c1,
    DUMP(c2, 1016) AS source_dump,
    RAWTOHEX(UTL_RAW.CAST_TO_RAW(c2)) AS source_hex
FROM zg_test
WHERE c1 = 1;
```

For the reported sample, the database character set is `AL32UTF8`, while the dump contains `66,fc,72` for the intended word `für`.

Confirm the original encoding with the source application or Oracle administrator before choosing a conversion. ISO-8859-1 and Windows-1252 share the byte for `ü`, but differ for other characters.

### Workaround: convert confirmed legacy bytes in Oracle

If the affected value contains ISO-8859-1 bytes incorrectly stored as `AL32UTF8` text, the following is a proposed workaround. Validate it on representative affected rows before using it for a production import:

```sql
SELECT
    c1,
    UTL_I18N.RAW_TO_CHAR(
        UTL_RAW.CAST_TO_RAW(c2),
        'WE8ISO8859P1'
    ) AS c2
FROM zg_test
WHERE c1 = 1;
```

The conversion works in two steps:

1. [`UTL_RAW.CAST_TO_RAW`](https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/UTL_RAW.html) exposes the stored bytes without changing them.
2. [`UTL_I18N.RAW_TO_CHAR`](https://docs.oracle.com/en/database/oracle/oracle-database/26/arpls/UTL_I18N.html) interprets those bytes using the specified **source** encoding and returns text in the Oracle database character set. With `AL32UTF8`, the result is UTF-8.

Apply the same expression inside the Exasol import so that Oracle performs the conversion before transferring the value:

```sql
IMPORT INTO test.t2 (c2)
FROM ORA AT OCI_ORACLE
STATEMENT '
    SELECT
        UTL_I18N.RAW_TO_CHAR(
            UTL_RAW.CAST_TO_RAW(c2),
            ''WE8ISO8859P1''
        ) AS c2
    FROM zg_test
    WHERE c1 = 1
'
ERRORS INTO test.error_table (CURRENT_TIMESTAMP)
REJECT LIMIT UNLIMITED;
```

The doubled quotes around `WE8ISO8859P1` escape the quotes inside the `STATEMENT` string. The target column list matches the single selected source column. See the [Exasol IMPORT reference](https://docs.exasol.com/db/latest/sql/import.htm) for connection and error-table requirements.

This changes the query result; it does not update the stored Oracle value.

**Apply the conversion only to values confirmed to contain bytes in that legacy encoding.** Applying it to already valid UTF-8 can corrupt the text. A value containing a mixture of encodings requires a separate repair strategy. This example targets `VARCHAR2`; adapt the approach separately for LOB or national-character data types and their size limits.

### Validate the result

Inspect the converted bytes in Oracle:

```sql
SELECT
    RAWTOHEX(
        UTL_RAW.CAST_TO_RAW(
            UTL_I18N.RAW_TO_CHAR(
                UTL_RAW.CAST_TO_RAW(c2),
                'WE8ISO8859P1'
            )
        )
    ) AS converted_hex
FROM zg_test
WHERE c1 = 1;
```

For this sample on `AL32UTF8`, the word `für` must be represented by `66C3BC72` rather than `66FC72`.

After the import, verify the expected text in Exasol:

```sql
SELECT c2 FROM test.t2;
```

Expected value for the sample below:

```text
Quelle für importierte Daten aus dem CRM des Serviceportals
```

Compare source and target row counts and inspect the error table. With `REJECT LIMIT UNLIMITED`, a statement can complete while rejecting rows.

For a permanent solution, correct the affected Oracle values and the upstream process that introduced incorrectly encoded bytes.

## Why JDBC may behave differently

Oracle JDBC converts database text to Java's UTF-16 strings, as described in [Oracle's Unicode programming guide](https://docs.oracle.com/en/database/oracle/oracle-database/21/nlspg/programming-with-unicode.html). Driver conversion paths can therefore affect how malformed text is encountered.

A successful JDBC import alone does not establish that the intended characters were preserved. Do not assume that JDBC automatically repairs the value. Compare the imported text against known expected values before using JDBC as an alternative.

## Reproduction

The following recreates the supplied malformed value. Use an isolated Oracle test schema with database character set `AL32UTF8`; the insert intentionally stores invalid UTF-8 bytes.

```sql
CREATE TABLE zg_test (
    c1 NUMBER,
    c2 VARCHAR2(200 BYTE)
);

INSERT INTO zg_test (c1, c2)
VALUES (
    1,
    UTL_RAW.CAST_TO_VARCHAR2(
        HEXTORAW(
            '5175656C6C652066FC7220696D706F7274696572746520446174656E206175732064656D2043524D206465732053657276696365706F7274616C73'
        )
    )
);

COMMIT;

SELECT c1, DUMP(c2, 1016) AS source_dump
FROM zg_test;
```

The value contains 59 bytes, including the invalid `FC` byte.

In Exasol, use an existing test schema and configured `OCI_ORACLE` connection. Create a fresh target:

```sql
CREATE TABLE test.t2 (
    c2 VARCHAR(200)
);
```

Run the unconverted import from the Problem section. On an affected Exasol version, the supplied test fails while writing `ERROR_TABLE.CSV_DATA`. Then test the converted import from the Workaround section and validate the text and row counts.

The byte sequence has been checked independently. The proposed conversion has not been executed against a live Oracle/Exasol environment for this article.

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
