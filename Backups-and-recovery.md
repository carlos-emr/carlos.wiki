# Backups and recovery

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Back up clinic data and practise restoring it when something goes wrong.

**For:** System administrators and junior technical staff.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Know what the backup includes

The Debian installation uses restic for scheduled encrypted backups. A usable recovery must cover both database records and stored documents, as well as the configuration and credentials needed to read them. Keep the repository and `RESTIC_PASSWORD` away from the application server. A second synchronized server does not preserve an earlier clean state if bad data is copied to it.

## Check the routine

Run `sudo carlos-ctl backup status` on the server to see the latest backup and verification times. Run `sudo carlos-ctl backup full` before an upgrade or planned data change; `sudo carlos-ctl backup verify` checks the newest database dump in a scratch database. Confirm that scheduled jobs, retention, and off-host copies match the clinic's recovery needs. Record who receives failure notices.

> **SCREENSHOT NEEDED — OP-BACKUP:** Capture synthetic `carlos-ctl backup status` output showing a recent backup and verification. Do not show repository credentials, patient filenames, or remote storage addresses.

## Recover after an incident

First agree with the clinic what point in time to restore and what newer work would be lost. Preserve the failed system for investigation. Use the point-in-time restore procedure in the installed `/usr/share/doc/carlos-emr/README.Debian`; it covers the package's actual repository and document layout. Restore in an isolated environment first when possible. Check charts, documents, sign-in, reports, and external connections before reopening the service. The [package guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/install-deb.md) explains where to find the full restore instructions.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Upgrades and migration](Upgrades-and-migration)

[Routine server maintenance](Routine-maintenance) · [When CARLOS is unavailable](Downtime-and-return-to-service)
