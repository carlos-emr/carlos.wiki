# How much room does a recovery need?

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

The backup directory on our Ubuntu training system occupied **28M**. Its staged database alone occupied **40M**. A quick look at the backup directory would have seriously underestimated the space needed for this rehearsal.

## Find the filesystem that will do the work

Use the actual paths on your installation. On our copy they were all on the same filesystem. In a private terminal we ran the following read-only checks.

```bash
df -h /var/lib/mariadb /var/lib/carlos-emr /var/backups/carlos-emr
df -i /var/lib/carlos-emr
sudo du -sh /var/lib/mariadb /var/lib/carlos-emr/CarlosDocument /var/backups/carlos-emr
```

Read **Mounted on** and **Avail** together. The three identical lines are a single pool of free space. At the end of this exercise the shared training disk was **98%** full. We stopped using the temporary receiver and reclaimed its space. Don’t start a new restore with that example as a capacity target.

![Three shared mount points in df and the separate inode count](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-backup-sizes-osdisk.png)

The next picture shows the sizes of our running database directory, document tree, backup directory and two directories staged for recovery. The names **db**, **files** and **expected.sha** were local to the rehearsal.

![Installed directories, backup storage, staged copies and file count](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-backup-sizes-ossize.png)

The database directory includes the server’s working files. A compressed repository, a logical SQL dump and an installed database measure different things.

## Compare the same tag over time

Use `sudo carlos-ctl backup snapshots`. Record the time and size for each tag. The picture is a shortened view of our saved snapshot listing.

![Three snapshot groups with sizes for db, binlog and files](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-backup-sizes-osgrowth.png)

| Snapshot date | db | files | binlog |
|---|---:|---:|---:|
| 15 December | 37.026 MiB | 3.901 MiB | 26.058 MiB |
| 16 December | 37.402 MiB | 4.286 MiB | 6.510 MiB |
| 17 December | 39.170 MiB | 4.758 MiB | 25.860 MiB |

The files snapshot grew by **0.857 MiB** from the first observation to the last. These samples cover unequal intervals and a tiny clinic. They don’t predict your daily growth. Compare the same tag on your own system over a representative period, including a busy day. Track repository disk use separately.

## Before reserving a window

- Map each working directory to a filesystem, including any temporary database and the destination of the unpacked files.
- Include the old copy you’ll keep for rollback, the staged copy, space for the database to load and grow, temporary work, logs and the next scheduled backup.
- Measure the highest usage during a trial. Check free bytes and free inodes again before the real run.
- Stop if the planned peak and your operating reserve won’t fit. Arrange capacity before starting. Keep the known recovery point intact.

For an older clinic import, include the staging database and archive as well. [Review the import space requirements](Migrating-from-OSCAR19#allow-enough-space-and-prepare-recovery).

[Backups and recovery](Backups-and-recovery) · [The service is active. Can staff sign in yet?](Service-startup) · [Check a CARLOS restore from the backup to the browser](Recovery-checkpoints) · [Routine server maintenance](Routine-maintenance)
