# Local IMPORT and EXPORT Fail With TLS Certificate Errors

## Problem

A local file import or export fails with a TLS certificate validation error, potentially after an update to Exasol 2025.1.0 or later. An export may leave an empty, 0-byte file.

Typical error messages include:

```text
ETL-5106: ... failed after 0 bytes.
SSL certificate problem: unable to get local issuer certificate
SSL peer certificate or SSH remote key was not OK
```

An accompanying Java error may also appear:

```text
javax.net.ssl.SSLHandshakeException:
Insufficient buffer remaining for AEAD cipher fragment (2).
Needs to be more than tag size (16)
```

## Cause

Starting with **Exasol 2025.1.0**, TLS certificate validation is enabled by default for external file connections, including HTTPS connections used by `IMPORT` and `EXPORT`. See [changelog 25090](https://docs.exasol.com/db/latest/changelogs/25090.htm).

For encrypted `LOCAL` imports and exports, the JDBC driver starts a temporary HTTPS server on the client and generates a self-signed certificate. The database connects to this server to transfer the data. Logs may therefore show an HTTPS endpoint even when the requested destination is a local file.

Older JDBC drivers do not automatically include the certificate's public key in the generated SQL statement. When the database requires certificate verification, these transfers can fail. The database login can still succeed because the file transfer uses a separate connection.

This client compatibility issue is a documented cause of the error; the error alone does not establish which client version is installed.

## Resolution

1. **Identify the client actually executing the transfer.** If an ETL tool such as Pentaho launches a shell script, check the program started by that script. It may use a separate EXAplus installation, JDBC JAR, or Python environment.

2. **Update the affected client to the latest available release compatible with the runtime.** The relevant requirements are:

   | Client | Required support |
   | --- | --- |
   | [Exasol JDBC driver](https://docs.exasol.com/db/latest/connect_exasol/drivers/jdbc.htm) | **24.2.0 or later** includes automatic public-key handling for local imports and exports. Use the latest available release. |
   | [EXAplus](https://docs.exasol.com/db/latest/connect_exasol/sql_clients/exaplus_cli/exaplus_cli.htm) | Update the EXAplus installation used by the job and ensure its JDBC driver includes the support introduced in 24.2.0. |
   | [PyExasol](https://exasol.github.io/pyexasol/) | Update the Python environment used by the job. **1.0.0** introduced automatic public-key inclusion for encrypted HTTP transport on Exasol DB 8.32.0 and later. Use the latest available release. |

3. **Verify that the job loads the updated client.** Check the executable path, effective Java classpath, or Python environment. Restart the affected application or job runner if necessary to load the replacement.

4. **Rerun the transfer.** Confirm that it completes without TLS errors and that the output contains the expected headers and records.

The JDBC change is documented in [changelog 19453](https://docs.exasol.com/db/latest/changelogs/19453.htm). The Python change is documented in the [PyExasol 1.0.0 release notes](https://exasol.github.io/pyexasol/master/changes/changes_1.0.0.html).

## Download links

- **[All Exasol clients and drivers](https://downloads.exasol.com/clients-and-drivers)** — central download portal for JDBC, ODBC, ADO.NET, EXAplus, and other available packages.
- [Drivers and libraries documentation](https://docs.exasol.com/db/latest/connect_exasol/drivers.htm).
- [Additional language drivers and connectors](https://docs.exasol.com/db/latest/connect_exasol/ecosystem_overview.htm).
- [PyExasol documentation and installation](https://exasol.github.io/pyexasol/).

## Empty CSV files and expected Excel output

An export that fails before transferring data can leave an empty file. This does not demonstrate that the source query returned no rows.

An SQL statement containing `INTO CSV` explicitly requests CSV output. Resolving the TLS error allows that transfer to proceed; creating an Excel workbook (`.xlsx`) requires an Excel output or conversion step in the surrounding application. Check that step after the CSV export succeeds. See the [EXPORT documentation](https://docs.exasol.com/db/latest/sql/export.htm).

## If the issue persists

For an independently managed HTTPS endpoint, investigate its certificate chain and the database loader's trust configuration; updating the client alone may not resolve an actual certificate trust problem.

If the certificate or AEAD handshake error continues, provide Exasol Support with the database, client, and Java versions, the complete error sequence, and the executed SQL with credentials and sensitive identifiers removed. The AEAD error alone is insufficient to identify its cause.

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
