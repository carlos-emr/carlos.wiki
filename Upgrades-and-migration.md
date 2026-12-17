# Upgrade CARLOS on Ubuntu

[Home](Home) / [Running CARLOS](System-administration) / Upgrade

**[See a stopped upgrade](Demo-upgrade-stop)** · [Recover an interrupted upgrade](Upgrade-recovery) · [Check a move to another host](Restore-rehearsal)

Use this runbook for an **existing CARLOS Debian installation on Ubuntu 26.04 amd64**. The worked example moves from 2026.08.0-beta10 to a local build of 2026.08.0-beta11. [See exactly what passed](Validation-record#upgrade-rehearsal). For a published upgrade, wait for the complete release assets, checksums and attestations and review the [release notes](Release-notes).

**Can I install beta 11 from GitHub?** Check [CARLOS releases](https://github.com/carlos-emr/carlos/releases) for the complete application set and [carlos-ctl releases](https://github.com/carlos-emr/carlos-ctl/releases) for the matching tool. The latest published pair we found was **beta 10** and **1.5.1**. The [beta 11 candidate](Validation-record) pictured here uses **1.5.2** and locally built application packages ending in `+wikidemo1`. If the required files or their verification evidence are missing, stop before changing the server. [Check the package set](Download-and-verify-packages#1-collect-one-release).

**[Print the comparison sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Upgrade-comparison.pdf)** · [BC worked example](Upgrade-comparison) · [Second-host restore](Restore-rehearsal)

**Before the window** · [Inventory](#record-the-starting-point) · [Exceptions](#preserve-clinic-settings-and-the-chart) · [Rehearse](#stage-and-rehearse)

**During the window** · [Backup](#freeze-writes-and-back-up) · [Install](#upgrade-together) · [Check](#verify-before-reopening) · [Recover](Upgrade-recovery)

## Migrate an OSCAR19 clinic

Moving from OSCAR19 is a separate [import and reconciliation](Migrating-from-OSCAR19) into an unused target. Choose the matching province, decline demo records and complete the import **before first sign-in**. For a server move, a province change or another data source, start with [data transfer planning](Data-import-and-export). Keep those changes separate from a package upgrade.

[Choose between an import, an upgrade and a restore](Move-decision) · [Measure working space](Backup-sizes) · [Pick a document to compare](Demo-recovery-letter)

## Record the starting point

**1. Agree on the window and recovery cutoff.** Name the operator and the person making the reopen decision. Record the time zone, the last permitted write, how work will be recorded during downtime and the latest time to start recovery.

Run these commands on the current server. Save the results in the protected change record.

```bash
dpkg-query -W carlos-emr carlos-emr-drugref carlos-ctl
dpkg-query -W libmodsecurity3t64 libmodsecurity-dev
sudo dpkg --audit
df -h /var /usr
sudo carlos-ctl check
sudo carlos-ctl db-info
sudo carlos-ctl backup status
```

Account for any deliberately absent package. Investigate an incomplete package, unhealthy service, failed migration, overdue backup or low space before proceeding. Record the provider, patient and appointment totals, known documents, pending work and last successful incoming and outgoing transactions. Keep identifiers out of shared logs.

![Starting inventory with beta10 EMR and DrugRef, carlos-ctl 1.3.7 and both Ubuntu libraries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inventory.png)

*A silent dpkg audit is expected. This example starts with all five packages installed.*

<details>
<summary>Show the starting migration history</summary>

![Before the upgrade the last successful migration shown for the demo is 1.0.59.62](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/schema-before.png)

*Keep the full database history. The screenshot shows its last six rows.*

</details>

## Preserve clinic settings and the chart

**2. Read [compatibility checks for your starting version](Upgrade-compatibility).** Finish open imports on the installed version. Check the original encryption key, chart mode, planner files, reminder selections, [custom storage](Server-configuration-reference#check-storage-before-moving-data), nginx settings, connection timeout and PIN recovery plan. Ensure every node is accounted for.

- If DrugRef was installed, include a matching new DrugRef. If it was deliberately omitted, use the [no-DrugRef commands](Upgrade-compatibility#older-package-layouts).
- From alpha13 or earlier, check the standalone renderer exception. From alpha15 or earlier, account for the separate administration package.
- Stop if an import is unfinished, if local files have no safe copy, or if you cannot recover the old version with its original data.

## Stage and rehearse

Record [the screen comparison](Workstation-checks) on your isolated copy before upgrading. Include one existing attachment you can open, one booking with a time and status, and the exact report filters to repeat.

**3. [Download, verify and simulate the complete release](Download-and-verify-packages).** Save both versions' verified packages and matching operator instructions. Ordinary `apt upgrade` cannot fetch a CARLOS release. A WAR swap skips package configuration and database work.

On a separate, restricted host, restore a consistent copy using the original packages, configuration, documents and keys. Isolate all outbound delivery, paid services, scheduled integrations and duplicate feeds. Apply the upgrade there first. Run the checks below, test rollback and record elapsed times. Use synthetic data for training or screenshots. For a protected clinic copy follow the clinic's access and retention rules.

![Simulation of the beta10 upgrade shows five upgrades, zero newly installed and zero to remove](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/simulate.png)

*Read the proposed changes on your installation. A different number of upgrades may be legitimate. Resolve every unexpected removal or downgrade.*

## Freeze writes and back up

**4. Begin the agreed maintenance window.** Confirm staff have saved work and signed out. Activate [downtime procedures](Downtime-and-return-to-service). Restrict access, pause external writers and outbound jobs, and account for queued messages, faxes, claims and lab results. Keep older application nodes offline. Ensure these controls survive an automatic restart.

Take a fresh backup **after the last write**. Keep access closed from here until sign-off.

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
```

![Backup completed, restore drill passed and status lists database, binary log and file snapshots](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/backup-drill.png)

*Record the time zone, last success, drill time and snapshot IDs. The example uses disposable local storage. A clinic needs a recoverable off-host copy.*

Verify the destination and separate recovery keys. Confirm coverage for external storage and the planner. The scratch drill only tests the database dump. **If backup or recovery is uncertain, postpone the upgrade.** Follow [Backups and recovery](Backups-and-recovery).

**What needs to agree before you run apt?**

- The package directory still contains the verified target set and no unrelated packages.
- The last write is covered by the recorded recovery point. Files, configuration, keys and the original packages are available.
- No import or background writer is still changing records. The person responsible for recovery is available.

If any item is uncertain, hold the change. A package downgrade alone cannot recover a database that has already migrated.

## Upgrade together

**5. Use the verified directory on the destination.** Confirm `pwd`. Repeat the simulation immediately before the change. The following commands are for the standard package set.

```bash
pwd
ls -1 ./*.deb
sudo apt-get -s install --no-remove ./*.deb
```

Compare with the approved plan. If it still matches, run the actual install and review the prompt.

```bash
sudo apt install --no-remove ./*.deb
```

The package stops the application and timers before unpacking. It replaces the web application, updates derived configuration, migrates the database and deploys the application and DrugRef together. Review configuration differences at any merge prompt. Protect local credentials and approved overrides. Expect a few minutes for deployment in addition to migration time. Let apt finish.

**If apt fails or a service stays down, keep access closed and use [Upgrade recovery](Upgrade-recovery).** Do not run a second install while the first is working.

### Check the installed set on the receiving side

Here’s the BC practice installation during a later review. We compared the installed versions with the expected build, checked the service rows, then checked the dates on the backup and recovery lines. A timer’s next run alone can’t establish that the previous job completed.

![The packages, running services and enabled timers on the BC host](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-upgrades-and-migration-boxbcpackages.png)

![Both BC backup timers active and the observed schedule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-upgrades-and-migration-boxbctimer.png)

![Last successful backup, last restore drill and local-only storage warning](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-upgrades-and-migration-boxbccheck.png)

[Read each part of the service check](Read-the-service-check) · [Check the correct receiver](Receiver-checks)

## Verify before reopening

**6. Compare the result to step 1.**

```bash
sudo dpkg --audit
dpkg-query -W carlos-emr carlos-emr-drugref carlos-ctl
dpkg-query -W libmodsecurity3t64 libmodsecurity-dev
sudo carlos-ctl db-info
sudo nginx -t
sudo systemctl is-active mariadb nginx carlos-emr carlos-emr-render-browser
sudo carlos-ctl check
sudo carlos-ctl cert status
sudo systemctl list-timers 'carlos-emr-*' --no-pager
```

![Post-upgrade package inventory showing matching beta11 builds, carlos-ctl 1.5.2 and paired 3.0.17 libraries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/updated.png)

*Check the installed Debian versions against the verified files. The local build suffix belongs only to this rehearsal.*

![Post-upgrade db-info ends in successful migrations through appointment search](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/schema.png)

*All expected migrations must succeed. Compare with the history for your release and province. The last number here is an example.*

Look for a clean audit, healthy services, valid nginx configuration, a trusted certificate, scheduled jobs and a passing application check. Investigate every warning. Verify the schema, data and workflows separately.

| Who checks | Evidence before sign-off |
| --- | --- |
| Operator | Reconcile starting totals, open work and selected document contents. Check error logs, off-host backups, timers and local settings. |
| Reception | Confirm named sign-in, correct date and provider, appointment details, patient search, demographics and phone review. |
| Clinician | Open a recent encounter and CPP, review allergies and medication history, confirm drug lookup, a saved eForm or PDF and reminder visibility. |
| Results and billing leads | Reconcile inbox queues, assigned ticklers, consultations, outstanding claims, incoming results and delivery acknowledgements. Check for duplicates before resuming any sender. |

In rehearsal, also create and reopen a fictional appointment, encounter, PDF and follow-up. On a live system use authorized checks and prearranged test routes. Never transmit a test claim, prescription or fax to a real recipient.

Compare [the same screens after the upgrade](Workstation-checks). Confirm the file behind the document row opens. Keep unresolved differences on the [recovery checklist](Upgrade-recovery).

**Record the comparison** · [Read the last successful migration](Upgrade-comparison#after--read-the-evidence-in-order) · [Check one known appointment and file](Workstation-checks) · [Investigate a difference](Upgrade-recovery)

## Return to service

**7. Reopen in stages.** Record clinical and technical approval, the time and outstanding issues. Restore feeds and staff access in the agreed order, reconcile downtime entries once and monitor the first normal activity. Take a post-upgrade backup and confirm the next scheduled run. Retain the pre-upgrade set through the agreed recovery period.

[Upgrade recovery](Upgrade-recovery) · [Compatibility checks](Upgrade-compatibility) · [Operator manual, section 8](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) · [Routine maintenance](Routine-maintenance)
