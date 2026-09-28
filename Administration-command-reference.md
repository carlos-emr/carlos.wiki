# Server administration commands

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Look up a server command, what it changes, and how to read its output.

**For:** System administrators and junior technical staff.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Where commands run

Run `carlos-ctl` on a Debian-package CARLOS server with an account allowed to use `sudo`. `man carlos-ctl` on the server and the [full command reference](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/carlos-ctl.md) explain arguments, files, and exit codes. The commands below are common entry points, not a substitute for their detailed reference.

| Need | Command | Expected check |
| --- | --- | --- |
| Deployment health | `sudo carlos-ctl check` | Read each probe and investigate failures. |
| Service state | `sudo carlos-ctl status` | Confirm application and timers are active. |
| Recent application logs | `sudo carlos-ctl logs -n 200` | Note the time and error before sharing a redacted extract. |
| Schema state | `sudo carlos-ctl db-info` | Compare migration state with the installed release. |
| Backup history | `sudo carlos-ctl backup status` | Check the latest backup and verification times. |
| Certificate | `sudo carlos-ctl cert status` | Check the certificate presented for the site name. |
| Firewall blocks | `sudo carlos-ctl waf tail` | Inspect a blocked request that never reached CARLOS. |

`restart` interrupts the application while it redeploys; allow roughly two minutes and run `check` afterward. `db-migrate`, `db-repair`, `rotate`, and `destroy-data` change persistent state and need their own procedure, backup, and approval from the site's operator. `backup verify` restores the newest database dump into a scratch database; it does not replace a full recovery rehearsal.

> **SCREENSHOT NEEDED — OP-COMMANDS:** Capture a synthetic terminal showing `carlos-ctl --help` and a redacted successful `carlos-ctl check`. Keep the command and result in the same frame.

## Related pages

[Server basics](Server-basics) · [Server configuration reference](Server-configuration-reference) · [Routine server maintenance](Routine-maintenance)
