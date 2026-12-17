# When an upgrade stops or checks fail

[Home](Home) / [Upgrade CARLOS](Upgrades-and-migration) / Recovery

**[Compare two stopping points in pictures](Demo-upgrade-stop)** · The version on disk can say beta 11 while configuration is still waiting.

**Keep clinical access and outbound integrations paused.** Tell the downtime lead what is unavailable and when you will reassess. Protect the last known good backup. If apt is still deploying, allow it to finish and monitor progress from another terminal.

**Has anything been written since the backup?** If you cannot rule that out, preserve the current state and record the time range before considering a restore. A newer transaction may be missing from the older copy.

[Locate the failure](#find-the-last-successful-step) · [Decide about recovery](#decide-whether-to-recover-the-old-installation) · [See a second-host restore](Restore-rehearsal) · [Compare the workstation](Workstation-checks)

## Find the last successful step

Record the time and time zone, original and target versions, first error, last successful operation and whether any staff or system could have written data. Collect only the necessary output in a protected location. Logs can contain patient information.

```bash
sudo dpkg --audit
dpkg-query -W carlos-emr carlos-emr-drugref carlos-ctl
sudo systemctl --failed --no-pager
sudo journalctl -u carlos-emr -n 100 --no-pager
sudo journalctl -u mariadb -n 50 --no-pager
sudo nginx -t
sudo carlos-ctl db-info
```

| Where it stopped | Next safe check |
| --- | --- |
| Before apt changed anything | Check [release files and dependencies](Download-and-verify-packages). An absent DrugRef companion, older Tomcat candidate or missing CLI needs a corrected package set. Simulate again. |
| Pre-install refused an import | Review [active imports](Upgrade-compatibility#imports-in-progress) with the operator who started the run. Confirm installed versions and service health before rescheduling. |
| Package configuration or nginx activation | Identify the first failure in the apt transcript. Check space, service policy and local configuration. Resolve the cause and test nginx. If configuration is pending, `sudo dpkg --configure -a` retries **all** pending packages and may restart services. Use it only within the window. |
| Database migration or schema validation | Confirm the configured database and logs. Keep all writers stopped. Follow the migration procedure below. |
| Service active but HTTPS unavailable | Verify DNS, certificate, listener, nginx and application logs. A short 502 during deployment can clear when startup completes. Persistent errors need [service troubleshooting](Monitoring-and-troubleshooting). |
| A recent note, reminder, PDF or contact appears wrong | Stop reopening. Compare with the protected baseline and [clinical configuration checklist](Upgrade-compatibility#preserve-clinical-configuration). Have the clinic lead assess missing or changed information. |

### The preview refused the package list

A simulation can stop before it installs a single file. In this [BC example](Demo-upgrade-stop), the missing companions made the proposed transaction impossible. Compare the installed versions with the starting list, correct the set and simulate again. Don’t run database recovery on the strength of this message.

![Incomplete simulation refused because the package requirements conflict](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resmissing.png)

### New version, unfinished configuration

Look at the two letters beside the version. **iU** means selected for installation and unpacked. In this example the operator had paused between unpacking and configuration. The service was inactive. Don’t open the clinic or start another installer while the first transaction is running.

![New versions alongside iU, an absent marker and an inactive service](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-reswait.png)

When the original process has ended, work from its first error. If the audit lists pending configuration, resolve that cause before following the [package recovery instructions](Installation-and-deployment#if-a-check-fails). Confirm a clear audit, a working service and matching records before reopening.

### Rehearse two decisions without damaging a database

Use a disposable copy and the original comparison sheet. These are discussion exercises. Leave the migration history and clinic data untouched.

1. **The schema check is unresolved.** Give the operator a successful package list and a migration result they cannot reconcile with the installed revision. Have them locate the last confirmed migration and the first error using the commands above. The correct stopping point is before a retry. Record the evidence needed from the release maintainer, the person deciding recovery and the time limit.
2. **The backup is good but the cutoff is unknown.** Give the operator a backup time and one later, fictional booking with no confirmed stop time. Protect both copies. Identify who can account for that booking, how to compare it on [the receiver](Recovery-checkpoints), and which system can accept writes. Keep access paused until the gap is accounted for and the decision is approved.

A successful exercise ends with the team naming the next safe action and the evidence it needs. There’s no reason to create a partial migration to practise either decision.

## Retry a failed migration

Use this path only after identifying and correcting the cause, confirming the intended package set and database, and securing a usable pre-change recovery point. If a migration partially wrote data or a checksum differs, get a migration review before retrying. Keep the original evidence.

```bash
sudo carlos-ctl db-migrate
```

Only after migration succeeds, start the application as described in the [operator manual, section 8](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian).

```bash
sudo systemctl start carlos-emr
sudo carlos-ctl db-info
sudo dpkg --audit
sudo carlos-ctl check
```

Resolve any outstanding package configuration. Repeat [the complete verification](Upgrades-and-migration#verify-before-reopening). Never change migration history just to clear a startup error. A package downgrade alone can leave the application reading an incompatible schema.

## Decide whether to recover the old installation

If the cause is unknown, the validation evidence is incomplete or you reach the agreed recovery deadline, escalate to the clinical and technical leads. Account for new activity **before** choosing a recovery point.

| Situation | Decision |
| --- | --- |
| No change applied | Confirm old package versions, service checks and data visibility. The old installation may be reopened with approval. |
| Upgrade wrote to the database, no subsequent clinical work | Recover the matched pre-upgrade software, database, documents, external properties and keys using the rehearsed recovery procedure. |
| New clinical work or external transactions occurred | Preserve the affected system and a separate current copy. Record later writes, received reports, acknowledgements and sent items. Agree on a recovery and reconciliation plan before restoring anything. |

## Recover and reconcile

1. Keep the failed host isolated. Prepare a separate recovery target with the original verified packages and matching environment. Suppress duplicate feeds, scheduled delivery and normal access.
2. Follow the **point-in-time recovery procedure for the version being restored**. The [package manual](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) explains the snapshot layout. Select explicit snapshot IDs. After an upgrade the newest snapshot may already contain migrated data.
3. Restore matching documents and configuration, including the original application key. Preserve the external modern chart setting. Verify annual review files, complete reminder selections, PIN compatibility and local service settings.
4. Use the matching database dump and the required sequence of binary logs. Respect the dump coordinates, time zone and agreed cut-off. A single log snapshot may not cover the period. Stop if the sequence is incomplete. Keep the database isolated from the upgraded application.
5. Reconcile totals, sampled charts, documents, queues and outstanding work against the baseline. Assign each downtime entry and later write to an accountable reviewer. Check receipts **before** replaying any prescription, fax, lab message or claim.
6. Repeat [technical and clinic checks](Upgrades-and-migration#verify-before-reopening) for the restored version. Have both leads sign off, reopen in stages and confirm the next off-host backup. Record the reason for recovery and changes needed before another attempt.

[Backups and recovery](Backups-and-recovery) · [Database migrations](Database-and-migrations) · [Downtime and return to service](Downtime-and-return-to-service) · [Get help](Help-and-support)
