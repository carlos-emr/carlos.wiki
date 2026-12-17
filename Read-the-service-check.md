# Read a service check before handing over the browser

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

Use this alongside [installation](Installation-and-deployment#check-the-running-system) or [upgrade](Upgrades-and-migration) on a package-managed host. The following screens come from two running Ubuntu 26.04 training systems. Local version suffixes identify the wiki build.

## Start with the packages

```bash
grep PRETTY_NAME /etc/os-release
dpkg-query -W carlos-emr carlos-emr-drugref carlos-ctl
sudo carlos-ctl check
```

Compare the application and DrugRef versions with the release you installed. The management tool has its own version.

![Ubuntu and the three packages on the Ontario training system](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxonbuild.png)

Find **packages** and **services** in the output. This section shows whether the services are running and the scheduled jobs are enabled.

![Service rows for MariaDB, nginx, CARLOS and its timers](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxonpackages.png)

## Read past the services

Check the application response, DrugRef and database lines. Here’s the database portion from the two training systems. Use the expected migration history for your version and province. The counts in these pictures are observations.

![Ontario DrugRef and database checks](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxonhealth.png)

![BC DrugRef and database checks](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxbchealth.png)

A successful lookup here still leaves [browser checks](Workstation-checks) to do. In particular, opening a patient screen needs a suitable training record.

[See the initial listener failure and the successful repeat](Service-startup) on a replacement training server.

## Check the backup dates

```bash
systemctl is-active carlos-emr-backup.timer
systemctl is-active carlos-emr-backup-verify.timer
systemctl list-timers --all --no-pager | grep carlos-emr-backup
```

The timers show what is scheduled. Look for a completed backup and a completed restore drill separately.

![Both timers active with the next scheduled runs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxontimer.png)

![The end of the Ontario check with dates and the local-only backup warning](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-read-the-service-check-boxoncheck.png)

Here the last line says **All checks passed**. The note immediately above still says the backups are on the same host. [Review off-host protection and a recovery test](Backups-and-recovery) before handover. A new installation can instead show no backup yet.

If anything failed, keep the system closed to normal use. Record the failing section and follow [the troubleshooting guide](Monitoring-and-troubleshooting). A passing command alone cannot release a migration target for sign-in.

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Backups and recovery](Backups-and-recovery) · [Check the clinic screens after an install or upgrade](Workstation-checks)
