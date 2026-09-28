# Routine server maintenance

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

A few regular checks can reveal a problem before staff discover it during a busy clinic day. Keep a record of the result and who is handling anything that needs attention. The intervals below are a starting point; adjust them to the installation and the clinic's operating arrangements.

## A short routine that catches trouble early

Each day, check `sudo carlos-ctl check` and `sudo carlos-ctl backup status`. Review failed scheduled jobs and enough application or web logs to spot a new error. Ask the clinic whether results, prescriptions, printing, and faxing are behaving normally; a green service check cannot prove every clinical task works.

Each week, confirm backup verification and available disk space. Review certificate expiry with `sudo carlos-ctl cert status`, pending OS security updates, and alerts for the server and database. Before applying changes, tell the clinic about any interruption and take the required backup.

Each month, review account and administrative access with the clinic, storage growth, off-host backup custody, and the site's restore rehearsal schedule. Keep an operations log of changes, checks, and unresolved risks. Follow the installed operator guide for the package's exact service and file layout.

> **SCREENSHOT NEEDED — OP-MAINTENANCE:** Capture a synthetic terminal with `carlos-ctl check`, `backup status`, and `cert status` summaries. Crop out keys, hostnames, and patient details.

If a check starts failing, record the time, the affected service, and what staff can still do. Do not hide a failed backup or certificate warning in a maintenance log without assigning someone to resolve it. The clinic needs to know whether the next working day is affected.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Backups and recovery](Backups-and-recovery) · [Upgrades and migration](Upgrades-and-migration)

[Administration commands](Administration-command-reference) · [Performance and capacity](Performance-and-capacity)
