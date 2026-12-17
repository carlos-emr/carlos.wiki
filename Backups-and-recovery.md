# Backups and recovery

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

CARLOS keeps structured records in MariaDB and uploaded files in a document store. A recovery needs both. The Debian package schedules encrypted backups with restic, but installation is only the beginning of backup setup: the default repository is on the same server as CARLOS.

[See a database and six PDFs restored to a second host](Restore-rehearsal) · [Print a comparison sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Upgrade-comparison.pdf)

## Know what the backup includes

The nightly backup produces separate snapshots for a database dump, closed binary logs, and files including patient documents and configuration. Together they can support point-in-time recovery. The server reads `RESTIC_REPOSITORY` and `RESTIC_PASSWORD` from the protected `/etc/carlos-emr/backup.env` file. Set the repository to storage outside this host and keep a separate copy of its password off the host; losing the password makes every retained encrypted backup unreadable. Also keep a separate protected copy of `encryption.util.secret.key` from `/etc/carlos-emr/carlos.properties`, which is needed to decrypt stored third-party credentials. A second synchronized server does not preserve an earlier clean state if damaged or deleted data is copied to it.

Choose the off-host destination and access method for your site, then use `sudoedit /etc/carlos-emr/backup.env` in a private session. Keep its file permissions restricted. The next scheduled run reads the changed file; run a backup yourself to check the new destination now. Configure `CARLOS_BACKUP_ALERT_WEBHOOK` or `CARLOS_BACKUP_ALERT_EMAIL` there so a failed job is reported; email delivery also needs a working `mail` command on the host. Do not put passwords or the encryption key in a shell command, ticket, or screenshot. The [package operator reference](https://github.com/carlos-emr/carlos-ctl/blob/4d2d2e95b025fbd4eca8677a108957a0dd70ec67/docs/carlos-ctl.md#the-configuration-loop) explains how this configuration file is used.

## Check the routine

Run the following on the server after changing the repository, and again when you need to confirm backup health:

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
```

The first command writes a backup. `verify` restores its newest database dump into a scratch database, and `status` shows when backup and verification last succeeded. Inspect the result of each command before treating the job as complete. The package schedules nightly encrypted backups and a weekly verification, but those jobs still need someone to notice a failure. Check retention and available space at the chosen destination; run `sudo carlos-ctl backup full` before an upgrade or planned data change.

![Successful full backup, scratch restore and status output with db, binlog and files snapshots](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/backup-drill.png)

*Check that the success and drill times are current. This local training repository is unsuitable as the only recovery copy.*

## Prepare for an upgrade

Use the [final backup checklist](Upgrades-and-migration#freeze-writes-and-back-up) after the last write. Retain the verified package set, original configuration, keys, database, documents and binary log sequence together with a protected record of the snapshot IDs and cut-off time. Preserve any separate storage and import archives. A post-upgrade backup can become the newest snapshot before you decide to recover.

**Could you do this without the source computer?** [Time an independent-host exercise](Recovery-checkpoints#when-the-original-host-is-unavailable) from the first failed check through an attachment opened on a workstation.

## Recover after an incident

First agree with the clinic what point in time to restore and what newer work would be lost. Preserve the failed system for investigation. Use the point-in-time restore procedure in the installed `/usr/share/doc/carlos-emr/README.Debian`, also [available in the source](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian); it covers the package's repository and document layout. `backup verify` alone does not prove that you can recover the whole application and its files. Restore a copy in an isolated environment when possible, then check sign-in, charts, documents, reports, and local connections before reopening service.

Practise the restore with a copy in an isolated environment and write down what you observed, including missing documents or integration settings. When a real incident happens, that record gives the clinic a realistic recovery time and makes it easier to explain which newer work may need to be re-entered.

[Recover an interrupted upgrade](Upgrade-recovery) explains how to choose a recovery point and reconcile work performed after the backup.

## Related pages

[Migrate from OSCAR19](Migrating-from-OSCAR19) explains the separate roles of the original O19 backups, the pre-import CARLOS recovery point, and the post-import backup. It also covers retaining the archive export: the nightly database dump does not include the separate `o19_archive` schema.

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Upgrades and migration](Upgrades-and-migration)

[Routine server maintenance](Routine-maintenance) · [When CARLOS is unavailable](Downtime-and-return-to-service)

[Allow room for the working copy](Backup-sizes) · [Follow a complete practice restore](Recovery-checkpoints) · [Compare the PDFs](Demo-recovery-letter)
