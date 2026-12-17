# Routine server maintenance

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

A few regular checks can reveal a problem before staff discover it during a busy clinic day. Keep a record of the result and who is handling anything that needs attention. The intervals below are a starting point; adjust them to the installation and the clinic's operating arrangements.

## A short routine that catches trouble early

Each day, check `sudo carlos-ctl check` and `sudo carlos-ctl backup status`. Review failed scheduled jobs and enough application or web logs to spot a new error. Ask the clinic whether results, prescriptions, printing, and faxing are behaving normally; a green service check cannot prove every clinical task works.

<details>
<summary>Show how a successful check can still include a backup warning</summary>

![End of the CARLOS service check with database and backup status and a local-storage warning](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/assessment.png)

*Read the notes above All checks passed. In this training example the backup is still on the same machine.*

</details>

Each week, confirm backup verification and available disk space. Review certificate expiry with `sudo carlos-ctl cert status`, pending OS security updates, and alerts for the server and database. Before applying changes, tell the clinic about any interruption and take the required backup.

Run `sudo systemctl list-timers 'carlos-emr-*' --no-pager --full` to check the schedule maintained by systemd.

![systemctl list-timers showing the backup, certificate renewal and backup verification units](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/timers.png)

*Check NEXT and LAST. Confirm the outcome of each job separately. A scheduled time alone cannot prove success.*

Each month, review account and administrative access with the clinic, storage growth, off-host backup custody, and the site's restore rehearsal schedule. Keep an operations log of changes, checks, and unresolved risks. Follow the installed operator guide for the package's exact service and file layout.

If a check starts failing, record the time, the affected service, and what staff can still do. Do not hide a failed backup or certificate warning in a maintenance log without assigning someone to resolve it. The clinic needs to know whether the next working day is affected.

## Keep the Tomcat libraries current

Ubuntu supplies these libraries through its normal updates. During a maintenance window, check the candidate versions and plan a CARLOS restart so the JVM loads the updated files. For a manual library update, use the following commands on the installed host.

```bash
sudo apt-get update
sudo apt-get install --only-upgrade libtomcat11-java tomcat11-common
sudo carlos-ctl restart
sudo carlos-ctl check
```

This updates installed Ubuntu libraries. For a CARLOS release, use the [package upgrade procedure](Upgrades-and-migration).

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Backups and recovery](Backups-and-recovery) · [Upgrades and migration](Upgrades-and-migration)

[Administration commands](Administration-command-reference) · [Performance and capacity](Performance-and-capacity)

[Compare three snapshots and check available space](Backup-sizes) · [Read the last backup and drill times](Service-startup)
