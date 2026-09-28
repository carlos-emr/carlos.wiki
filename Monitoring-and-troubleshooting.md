# Monitoring and troubleshooting

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Start with what the person at the screen experienced. “The site is slow” and “the PDF did not open” lead to different checks, even if both happen on the same server. Note the time, account role, page, and visible error before searching logs. Those clues let you narrow the issue without asking anyone to share patient details.

## Start with what the person saw

Ask which task failed, when it last worked, who is affected, and whether a message appeared. On the server, run `sudo carlos-ctl check`, then `sudo carlos-ctl status` and `sudo carlos-ctl logs -n 200`. Record the time before reading logs; remove patient data before sharing them.

| Symptom | First place to look |
| --- | --- |
| 502 error just after restart | Application journal; the webapp can take about two minutes to deploy. |
| Drug search empty | `carlos-ctl check` and DrugRef service status. |
| eForm PDF fails | `journalctl -u carlos-emr-render-browser`, then application logs. |
| A particular action vanishes | `sudo carlos-ctl waf tail`; a blocked request may never reach application logs. |
| Slow charts or uploads | Server memory, CPU, disk, database, and [capacity guidance](Performance-and-capacity). |
| Outdated backup | `carlos-ctl backup status`, scheduler and repository access. |

> **SCREENSHOT NEEDED — OP-TROUBLESHOOT:** Capture synthetic failed `carlos-ctl check` output and the relevant journal or WAF result. Show the same timestamp across the two views; redact addresses and record content.

Change one thing at a time, repeat the original task, and run `check` again. If the clinic cannot work, use [When CARLOS is unavailable](Downtime-and-return-to-service) while technical staff investigate. The [package troubleshooting guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/install-deb.md) has release-specific causes and recovery steps.

When you find a cause, verify the fix in the same workflow that failed and tell the clinic what changed. Keep the original symptom and the command output in the incident record. This makes a recurring issue easier to recognize and prevents a green service status from being mistaken for a working clinic task.

## Related pages

[Help and support](Help-and-support) · [Backups and recovery](Backups-and-recovery)

[Routine server maintenance](Routine-maintenance) · [When CARLOS is unavailable](Downtime-and-return-to-service)

[Performance and capacity](Performance-and-capacity) · [Administration commands](Administration-command-reference)
