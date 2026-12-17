# Check a backup on a second host

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

A successful **backup verify** is a useful first check. Can another machine read the database and the files from the same recovery point? We tried that with a BC training installation and a separate Ubuntu 26.04 host.

**Two exercises.** Steps 1–3 check the database and files. [The application check](#open-the-restored-chart-on-the-receiving-server) follows a chart document through a second restore and a file ownership correction. In the first exercise we tested the components separately. We loaded the recovered SQL into an empty, separately named schema and staged the files away from the running application. We did not switch CARLOS to that schema, restore live service, replay later binary logs or test an off-site outage. For a replacement server use the [packaged recovery procedure](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) for the exact version being recovered.

**For a full Ontario example** follow [the recovery timeline and comparisons](Recovery-checkpoints), then [reopen a letter on the receiving installation](Demo-recovery-letter).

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

## Open the restored chart on the receiving server

**A second exercise, with the application connected.** After finishing the [upgrade rehearsal](Demo-upgrade-stop) we verified that both hosts already ran the **same** beta 11 candidate and CLI. No packages changed during this move. The source stayed available as the return path. Both machines were isolated and held only fictional BC records.

### Prepare a receiver you can discard

1. Record the exact builds, province and recovery point. Keep the old host authoritative. Block ordinary access and outbound delivery on the receiver while rehearsing.
2. Compare the stored settings with the receiver's settings in private. Check database connections, document roots, ownership, local service accounts, site identity and keys. Keep delivery destinations out of a training copy.
3. Restore the matching backup set to a private staging area. Check the manifest. Use the packaged recovery instructions for the installed release when bringing a replacement server into service.

![Receiver hostname, matching package versions, province and six staged PDF checks](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostbuild.png)

We kept this receiver's own local service settings, certificate and application accounts for the operating system. We used the restored practice database for CARLOS sign-in. With the application stopped we preserved the receiver's starting state, loaded the practice dump into its application database and placed the restored document files under the configured root. This part used a **disposable target** with no clinic writes.

### Check the service and the data separately

After startup we repeated **carlos-ctl check**. One early check failed during startup. The repeat completed successfully. The pairs below are **source / restored** in the order patients, appointments and providers. We also checked all six PDF hashes at the installed location.

![Matching 3000, 11 and 24 counts with the successful package check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostcount.png)

We signed in to the receiving installation and opened a known fictional master record.

![Training record opened after the application was connected to the restored database](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-movechart.png)

Choose **Documents**. Check the title and record before opening the attachment.

![Five documents on the selected practice chart including the sample used for comparison](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-movelist.png)

### The file matched. Why couldn't CARLOS open it?

The first attempt returned an error. We kept the receiver closed. The file existed and its SHA-256 matched. Neither check had asked whether the application could read it.

![Error 500 on the first attempt to open the staged practice file](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-movefail.png)

A read test as the application's service account failed. The restored directory and sample file were owned by the backup account. Our checksum check had run as an administrator.

![Directory and PDF owned by the backup account with the application read test returning Unreadable](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostbefore.png)

We compared ownership and modes with the source and the original package-created directories. On this isolated receiver we corrected the restored ownership to match. The directory mode stayed **2750**, the file stayed **0640**, and the read check passed. Use the owners defined for your deployment. Avoid broadening access to the whole document store.

![Same modes with the installed application owner and a successful read test](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostafter.png)

We reopened the row from the application. This time the browser displayed the PDF. The file served from that link was **47,212 bytes** and its SHA-256 matched the original. The other five files also passed their on-disk comparison.

![Browser PDF viewer opened from the restored training chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-moveopened.png)

![Matching sample checksum on the receiver and the saved source manifest](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostpdf.png)

### Record the return path

This rehearsal ended with the original practice host still available. There was no DNS change, production traffic, delivery test, off-site recovery or replay of later writes. For an actual move, keep a time-stamped decision point. Before any new writes, a failed check can leave the old service in charge. Once new writes might exist, preserve both states and reconcile first. Keep just one writable service available.

## 4 · Decide what still needs proving

For a full service rehearsal, record the outcome for each of these checks, including the original settings and keys in place, a supported application start, a named sign-in, a known file opened from its chart, a saved entry, a report and the [workstation checks](Workstation-checks). Keep delivery services isolated. For recovery beyond the dump, follow the version-specific binary-log steps and reconcile newer work before reopening. Protect or dispose of all restored copies under your retention policy.

[Backups and recovery](Backups-and-recovery) · [When an upgrade stops or checks fail](Upgrade-recovery) · [Compare an upgrade before reopening CARLOS](Upgrade-comparison)
