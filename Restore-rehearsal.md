# Check a backup on a second host

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

A successful **backup verify** is a useful first check. Can another machine read the database and the files from the same recovery point? We tried that with a BC training installation and a separate Ubuntu 26.04 host.

**Scope.** This is a database and file restore exercise. We loaded the recovered SQL into an empty, separately named schema and staged the files away from the running application. We did not switch CARLOS to that schema, restore live service, replay later binary logs or test an off-site outage. For a replacement server use the [packaged recovery procedure](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) for the exact version being recovered.

## 1 · Identify one backup set

On the test source we stopped application writes, ran a full backup and verified it. In a private terminal use the following to find the matching snapshots.

```bash
sudo carlos-ctl backup status
sudo carlos-ctl backup snapshots
```

![Two backup sets on the BC source with distinct database, binlog and files entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-restore-rehearsal-drsource.png)

The second set has database snapshot `c53ab235` and files snapshot `fddd9e99`. Those IDs belong only to this example. Match host, time and tag in your repository. Keep the binary logs and the corresponding recovery coordinates if you need a later point in time.

## 2 · Stage files and database separately

Our isolated source had a single repository for this host and no concurrent backups. We restored the latest **files** and **db** snapshots to fresh staging directories. The test used `latest` only after confirming the IDs. In a shared repository use the exact snapshot IDs. Keep all staging paths outside the backup helper’s `work` directory.

![The selected files snapshot restored into a separate staging folder](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-restore-rehearsal-drfiles.png)

![Database snapshot restored into the other staging folder](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-restore-rehearsal-drdb.png)

For a rehearsal use empty, protected destinations writable by the backup service. Verify your chosen paths and snapshot IDs before running either restore. For example, with those four values set in your shell, the command shapes are as follows.

```bash
sudo carlos-ctl backup restic restore "${FILES_ID:?set FILES_ID}" --target "${FILES_STAGE:?set FILES_STAGE}"
sudo carlos-ctl backup restic restore "${DB_ID:?set DB_ID}" --target "${DB_STAGE:?set DB_STAGE}"
```

The files snapshot contains sensitive settings as well as documents. Protect it as carefully as the database. On a rebuilt host the matching configuration and original encryption material matter. A newly generated key cannot read the old encrypted settings.

## 3 · Read the copy on another machine

We moved the staged material privately to **wiki-bcup**, a second network-isolated host with the same CARLOS package version. We checked the dump location, the presence of the restored settings file and six previously recorded PDF digests. The screenshot prints no configuration contents.

![Second host showing the staged SQL path, the settings check and six matching files](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-restore-rehearsal-drmanifest.png)

On that disposable host we created a separate empty database named `rehearsal`, confirmed the dump contained no database switch and loaded it there. We then counted the same three tables. These read-only queries apply only to that scratch schema.

```bash
sudo mariadb rehearsal -e 'SELECT COUNT(*) FROM demographic'
sudo mariadb rehearsal -e 'SELECT COUNT(*) FROM appointment'
sudo mariadb rehearsal -e 'SELECT COUNT(*) FROM provider'
```

![Source and recovered counts aligned side by side on the receiving host](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-restore-rehearsal-drcompare.png)

All three agreed at **3,000**, **11** and **24**. The six matching files were a sample. Check the full inventory for a real recovery. Record missing files, exceptions, time taken and the last recoverable write.

## 4 · Decide what still needs proving

A complete service rehearsal also needs the original settings and keys in place, a supported application start, a named sign-in, a known file opened from its chart, a saved entry, a report and the [workstation checks](Workstation-checks). Keep delivery services isolated. For recovery beyond the dump, follow the version-specific binary-log steps and reconcile newer work before reopening. Protect or dispose of all restored copies under your retention policy.

[Backups and recovery](Backups-and-recovery) · [When an upgrade stops or checks fail](Upgrade-recovery) · [Compare an upgrade before reopening CARLOS](Upgrade-comparison)
