# Increased full backup duration due to insufficient archive space

## Environment and symptoms

A customer reported longer full backups of the production database to a local archive volume after updating to Exasol 2025.1.16.

| Backup date | Duration |
| --- | --- |
| October 9, 2026 | 5 hours 23 minutes |
| December 8, 2026 | 9 hours 42 minutes |
| December 15, 2026 | 11 hours 50 minutes |

The monthly maximum RAW database size also increased. The following rounded example values illustrate the trend:

| INTERVAL_START | RAW_OBJECT_SIZE_MAX |
| --- | ---: |
| 2026-10-01 00:00:00 | 50000 |
| 2026-11-01 00:00:00 | 54500 |
| 2026-12-01 00:00:00 | 55500 |

The values show an increase of approximately 11% between October and December. Monthly RAW maxima provide growth context, but do not represent actual backup sizes.

## Cause

The investigation attributed the longer backup times to insufficient free space in the local archive volume. During the affected backup runs, reclaiming space from expired and unusable backups added overhead and delayed the thread writing the current backup.

For local archive volumes, Exasol documents that expired backups are removed after a successful backup when sufficient space is available. If space runs out during a backup, expired backups are removed to allow that backup to continue. Cleanup is therefore not necessarily confined to a separate period after writing has finished. See [Backup essentials](https://docs.exasol.com/db/latest/administration/on-premise/backup_restore/backup_essentials.htm).

## Resolution

Expanding the local archive volume restored backup durations to their previous levels in the reported case.

Size the archive for retained full and incremental backups, an additional full backup while the previous backups remain stored, and expected growth. Account for redundancy when translating usable archive capacity into physical disk requirements. See [Backup disk space calculation](https://docs.exasol.com/db/latest/administration/on-premise/backup_restore/backup_disk_space.htm).

## Recommended checks

- **Archive capacity:** Record usable free space before and during each backup. Include other databases sharing the archive and check retention settings and expired or unusable backup accumulation.
- **Backup phases:** Correlate backup and storage logs with the slowdown. Distinguish time spent writing, validating, and cleaning up; total elapsed time alone does not identify the bottleneck.
- **Comparable throughput:** Compare actual backup bytes and write-phase duration for equivalent full backups. RAW database size alone is not a suitable throughput measure.
- **Storage activity:** Check read/write latency and throughput per node, concurrent backups, and other storage activity. Low SQL activity does not rule out a storage bottleneck.
- **Verification and monitoring:** Compare subsequent full backups with the baseline and alert when free archive space is insufficient for the next expected full backup plus a growth margin.

## Hardware follow-up

Hardware fault diagnosis and repair are outside the scope of this article. However, controller and disk health should still be checked when investigating reduced backup throughput.

Ask the hardware team to review controller and disk errors, degraded arrays or rebuilds, and controller cache status where applicable. Compare storage latency and throughput before the failure and after repair. Assess the January slowdown separately from the earlier archive-capacity issue.

## References

- [Backup essentials](https://docs.exasol.com/db/latest/administration/on-premise/backup_restore/backup_essentials.htm)
- [Backup disk space calculation](https://docs.exasol.com/db/latest/administration/on-premise/backup_restore/backup_disk_space.htm)

*We appreciate your input! Share your knowledge by contributing to the Knowledge Base directly in [GitHub](https://github.com/exasol/public-knowledgebase).*
