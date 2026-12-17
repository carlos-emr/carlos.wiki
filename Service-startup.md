# The service is active. Can staff sign in yet?

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

We saw two surprises on the restored practice server. Tomcat wasn’t ready when the first check ran. Later the backup check passed with a note we still needed to follow up.

## Read the first failure

On the intended receiver, use these status checks from an authorized terminal. Keep log output private.

```bash
systemctl is-active mariadb carlos-emr nginx
sudo journalctl -u carlos-emr -n 30 --no-pager
sudo carlos-ctl check
```

The units were active and the journal had a **Started** entry.

![Active database, application and web services with the recorded start time](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-relogs.png)

Our first check, immediately after startup, said **nothing is listening on 18080**. We let startup finish and repeated the full check. This picture compares the two saved outputs.

![Initial listener failure and successful repeat on the restored installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-rewait.png)

If it persists, keep the first failing line, the start time and the corresponding journal entries. [Review the service checks](Read-the-service-check) before reopening the clinic. A later success on our receiver doesn’t explain a persistent failure on another host.

## Read the notes below backups

The later run ended in **All checks passed**. Just above that line, the installation reported a local backup, no restore drill and storage on the same host.

![Successful check with two notes about backup protection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-reservice.png)

Check the scheduled jobs and backup history separately.

```bash
systemctl list-timers --all --no-pager | grep carlos-emr-backup
sudo carlos-ctl backup status
```

Here are the backup and verification schedules on the **source**. Compare **LAST** and **NEXT**.

![Source backup and restore verification timers](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-ostimers.png)

On the **receiver**, both timers were active and **last drill** still said **NEVER**. The source’s successful drill did not establish the state of the receiver’s own repository.

![Active timers and a last drill value of NEVER on the receiver](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-remonitor.png)

## Close the loop

With capacity and a suitable window on the isolated server, we ran `sudo carlos-ctl backup verify`. This performs real restore work. We checked the exit result and looked at **last drill** again.

![Successful verification and the updated drill timestamp](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-relast.png)

Then we repeated `sudo carlos-ctl check` and read the backup section. This time the drill was recorded. The same-host storage note remained.

![Backup and drill both present with the same-host storage note](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-service-startup-refinal.png)

Record the last successful backup, last successful verification and where an independent copy can be recovered. Flag a missed schedule, failed job or stale timestamp for the responsible operator. A local drill leaves loss of the entire host untested. Finish the application check by [opening the practice letter](Demo-recovery-letter#on-the-receiver).

[Read a service check before handing over the browser](Read-the-service-check) · [Check a CARLOS restore from the backup to the browser](Recovery-checkpoints) · [Routine server maintenance](Routine-maintenance)
