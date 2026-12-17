# Compare an upgrade before reopening CARLOS

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

[Print the one-page comparison sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Upgrade-comparison.pdf) · [Follow the installation runbook](Upgrades-and-migration) · [Check a backup on a second host](Restore-rehearsal)

Use one sheet on the rehearsal copy and a fresh one for the actual change. Keep the evidence in the protected change record. Write test labels on the sheet. Leave names, record contents, credentials and keys off it.

## The BC rehearsal at a glance

In this earlier rehearsal we upgraded the BC demo on Ubuntu 26.04 amd64 from the published beta 10 packages to a locally built beta 11 candidate. The earlier [Ontario rehearsal](Validation-record#upgrade-rehearsal) used a separate installation. Use your own counts for comparison.

| Compared | Before | After |
| --- | --- | --- |
| CARLOS and DrugRef | 2026.08.0~beta10 | 2026.08.0~beta11+wikidemo1 |
| carlos-ctl | 1.3.7 | 1.5.2 |
| Last successful migration | 1.0.59.62 | 1.0.59.84 |
| Demographic, appointment, provider rows | 3,000 · 11 · 24 | 3,000 · 11 · 24 |
| PDF digests | Six recorded | All six matched |
| Package audit and services | Checks passed | Clean audit, four services active |

## Before · record versions and the recovery point

Use the [starting inventory](Upgrades-and-migration#record-the-starting-point) on the current server. Record the province, exact versions and last successful migration. Pick the booking, document, saved entry and report that you will compare afterward.

In the directory containing **only the verified target packages**, preview a standard installation with DrugRef.

```bash
pwd
sudo apt-get -s install --no-remove ./*.deb
```

![BC simulation proposing five upgrades and no removals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-bcplan.png)

Here the five upgrades included two library packages. Stop if the list differs from your intended set. [Older layouts or deliberately omitted DrugRef](Upgrade-compatibility#older-package-layouts) have their own instructions.

After [closing access and pausing writers](Upgrades-and-migration#freeze-writes-and-back-up), take and verify the final backup. Review each result before starting the next command.

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
```

![Full backup, restore drill and status on the BC beta 10 rehearsal server](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-bccopy.png)

The timestamps for both **last success** and **last drill** should belong to this change. Record the snapshot IDs. This sandbox used local storage. A clinic needs an independent recovery copy.

## During · compare the transaction with the preview

Follow [Upgrade together](Upgrades-and-migration#upgrade-together) once. A simulation does not install anything. Save the actual package transcript and record any prompts or errors. Leave time for deployment and migrations.

![Lines from the saved BC installation log with the old and new packages and the final check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-drhistory.png)

`upgrade.log` and `check.log` were our saved transcripts. You can see which version replaced beta 10, when DrugRef deployed and the note about the local-only backup.

## After · read the evidence in order

```bash
dpkg-query -W carlos-ctl carlos-emr carlos-emr-drugref
sudo dpkg --audit
sudo carlos-ctl db-info
sudo systemctl is-active mariadb nginx carlos-emr carlos-emr-render-browser
sudo carlos-ctl check
```

![New CLI, EMR and DrugRef versions with BC still selected and a silent package audit](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-drgrade.png)

Compare the last successful entries in both `db-info` outputs and check for failures or pending work. The picture shows the final three successful lines from each saved transcript. A filtered excerpt alone cannot establish success.

![Tail of each saved migration history, ending at 1.0.59.62 and 1.0.59.84](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-drmigrate.png)

![Six matched PDF digests, the three pairs of counts and four active services](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-bccompare.png)

Here the three rows of `paste counts after` are demographics, appointments and providers in that order. These filenames belonged to our comparison, so use your own evidence. A count can stay the same while an individual record changes.

[Read a service check line by line](Read-the-service-check) · [Compare before and after](Receiver-checks)

## Last check · work from a workstation

Open an existing booking, saved entry and previously stored PDF under a named account. Compare a familiar report with the same filters and dates. The pictures below show the **Ontario workstation example** used to illustrate this part of the sheet.

![Reopened practice appointment with its date and status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterappt.png)

![Known saved document in the workstation check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterdoc.png)

[Finish the workstation checks](Workstation-checks). Record **hold**, **recover** or **reopen**, who made the decision and when. If a known record differs or the cause of a failure is unclear, leave access restricted and [start recovery assessment](Upgrade-recovery).

<details>
<summary>Preview the blank comparison sheet</summary>

![Blank before and after comparison worksheet for the operator](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-upgrade-comparison-upgrade-comparison.png)

</details>

[Upgrade CARLOS on Ubuntu](Upgrades-and-migration) · [When an upgrade stops or checks fail](Upgrade-recovery) · [Check the clinic screens after an install or upgrade](Workstation-checks)
