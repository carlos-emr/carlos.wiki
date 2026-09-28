# Routine server maintenance

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Keep up with server checks, backups, and maintenance.

**For:** System administrators and junior technical staff.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## A short routine that catches trouble early

Each day, check `sudo carlos-ctl check` and `sudo carlos-ctl backup status`. Review failed scheduled jobs and enough application or web logs to spot a new error. Ask the clinic whether results, prescriptions, printing, and faxing are behaving normally; a green service check cannot prove every clinical task works.

Each week, confirm backup verification and available disk space. Review certificate expiry with `sudo carlos-ctl cert status`, pending OS security updates, and alerts for the server and database. Before applying changes, tell the clinic about any interruption and take the required backup.

Each month, review account and administrative access with the clinic, storage growth, off-host backup custody, and the site's restore rehearsal schedule. Keep an operations log of changes, checks, and unresolved risks. Follow the installed operator guide for the package's exact service and file layout.

> **SCREENSHOT NEEDED — OP-MAINTENANCE:** Capture a synthetic terminal with `carlos-ctl check`, `backup status`, and `cert status` summaries. Crop out keys, hostnames, and patient details.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Backups and recovery](Backups-and-recovery) · [Upgrades and migration](Upgrades-and-migration)

[Administration commands](Administration-command-reference) · [Performance and capacity](Performance-and-capacity)
