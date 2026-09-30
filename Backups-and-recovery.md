# Backups and recovery

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

CARLOS keeps structured records in MariaDB and uploaded files in a document store. A recovery needs both. The Debian package schedules encrypted backups with restic, but installation is only the beginning of backup setup: the default repository is on the same server as CARLOS.

## Know what the backup includes

The nightly backup produces separate snapshots for a database dump, closed binary logs, and files including patient documents and configuration. Together they can support point-in-time recovery. The server reads `RESTIC_REPOSITORY` and `RESTIC_PASSWORD` from the protected `/etc/carlos-emr/backup.env` file. Set the repository to storage outside this host and keep a separate copy of its password off the host; losing the password makes every retained encrypted backup unreadable. Also keep a separate protected copy of `encryption.util.secret.key` from `/etc/carlos-emr/carlos.properties`, which is needed to decrypt stored third-party credentials. A second synchronized server does not preserve an earlier clean state if damaged or deleted data is copied to it.

Choose the off-host destination and access method for your site, then edit `backup.env` with an administrator account. Keep its file permissions restricted. The next scheduled run reads the changed file; run a backup yourself to check the new destination now. Configure `CARLOS_BACKUP_ALERT_WEBHOOK` or `CARLOS_BACKUP_ALERT_EMAIL` there so a failed job is reported; email delivery also needs a working `mail` command on the host. Do not put passwords or the encryption key in a shell command, ticket, or screenshot. The [package operator reference](https://github.com/carlos-emr/carlos-ctl/blob/1.1.1/docs/carlos-ctl.md#the-configuration-loop) explains how this configuration file is used.

## Check the routine

Run the following on the server after changing the repository, and again when you need to confirm backup health:

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
```

The first command writes a backup. `verify` restores its newest database dump into a scratch database, and `status` shows when backup and verification last succeeded. Inspect the result of each command before treating the job as complete. The package schedules nightly encrypted backups and a weekly verification, but those jobs still need someone to notice a failure. Check retention and available space at the chosen destination; run `sudo carlos-ctl backup full` before an upgrade or planned data change.

> **SCREENSHOT NEEDED — OP-BACKUP:** Capture synthetic `carlos-ctl backup status` output showing a recent backup and verification. Do not show repository credentials, patient filenames, or remote storage addresses.

## Recover after an incident

First agree with the clinic what point in time to restore and what newer work would be lost. Preserve the failed system for investigation. Use the point-in-time restore procedure in the installed `/usr/share/doc/carlos-emr/README.Debian`, also [available in the source](https://github.com/carlos-emr/carlos/blob/release/2026.08/debian/carlos-emr.README.Debian); it covers the package's repository and document layout. `backup verify` alone does not prove that you can recover the whole application and its files. Restore a copy in an isolated environment when possible, then check sign-in, charts, documents, reports, and local connections before reopening service.

Practise the restore with a copy in an isolated environment and write down what you observed, including missing documents or integration settings. When a real incident happens, that record gives the clinic a realistic recovery time and makes it easier to explain which newer work may need to be re-entered.

## Related pages

[Migrate from OSCAR19](Migrating-from-OSCAR19) explains the separate roles of the original O19 backups, the pre-import CARLOS recovery point, and the post-import backup. It also covers retaining the archive export: the nightly database dump does not include the separate `o19_archive` schema.

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Upgrades and migration](Upgrades-and-migration)

[Routine server maintenance](Routine-maintenance) · [When CARLOS is unavailable](Downtime-and-return-to-service)
