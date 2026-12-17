# Check a CARLOS restore from the backup to the browser

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

**For a CARLOS backup.** We restored an Ontario training clinic into a separate, isolated Ubuntu 26.04 container. The starting point was a full backup taken with application writes stopped. Use the [packaged recovery procedure for this revision](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) for the restore itself. Never practise over the working clinic.

## 1. Name both machines

We installed the same local packages on a disposable receiver. On the source, we recorded its hostname, OS and package versions, then [opened a known practice document](Demo-recovery-letter#on-the-source).

![Source hostname, Ubuntu release and installed package versions](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-osbuild.png)

Stop other writers and follow the [backup procedure](Backups-and-recovery) for the planned cutoff. In this example the source application stayed stopped while MariaDB served the backup and count checks.

![Source application inactive with MariaDB active](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-osstopped.png)

## 2. Choose a matching set

The source operator ran `sudo carlos-ctl backup full` and `sudo carlos-ctl backup verify`. These are the last lines of the two saved runs.

![Backup complete and restore drill passed on the source](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-osverify.png)

Use `sudo carlos-ctl backup snapshots` to check **host**, **time** and **tag**. We saved that listing as `snapshots.log`. The three rows below span three seconds. The IDs belong only to this exercise.

![The db, binlog and files snapshots from the same full backup](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-osthree.png)

We recovered to the frozen backup point. Keep the associated log information. A request to restore later activity needs a separate replay plan.

## 3. Stage the copy before replacing anything

Transfer the selected database and files through the protected rehearsal path. Keep the receiver isolated, preserve its original state and check the hostname again. These are the staged directories on **wiki-checkpoint**.

![Receiving hostname and matching package versions above the staged directories](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-reproof.png)

On our test system a prepared SQL dump was present and all staged PDFs matched their source checksums. The dump contains table replacement statements. Running it against the wrong database could destroy data. The number of statements says nothing about whether the restore will succeed.

![Prepared SQL dump and the comparison against the staged file list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-redump.png)

## 4. Compare the restored data with the source

On the disposable receiver we stopped the application, preserved the initial database, settings and document directory, and restored the database and matching document tree. We carried over the source installation’s required encryption material privately while keeping the receiver’s own database connection and local certificate. Review the installed version’s configuration and ownership before startup.

| Counted at the same point | Source | Receiver |
|---|---:|---:|
| Demographics | 3,004 | 3,004 |
| Appointments | 19 | 19 |
| Providers | 25 | 25 |
| Document rows | 29 | 29 |

The first two source counts came from read-only queries. Repeat with the same tables and scope at both ends.

![Source demographic and appointment counts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-oscount.png)

We saved the four results in the order above as `expected` and `actual` in the rehearsal directory. A difference is a reason to stop and reconcile the snapshot times and scope.

![Side-by-side source and receiver counts in the same order](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-recounts.png)

## 5. Test a real file as the application user

There were 29 document rows and 14 PDFs in our file comparison. These are different inventories. Count database rows against database rows, then match individual files by path and digest.

![Twenty-nine database rows and fourteen lines in the source PDF manifest](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-osqueues.png)

We compared all 14 PDFs again **in the restored location**. Here `expected.sha` is our file manifest and `letter.sha` singles out the letter we planned to open.

![Fourteen final file matches and a successful check of the chosen letter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-refile.png)

A system administrator may be able to read a file even when the application cannot. Compare ownership with the installed layout, including parent directories. Check readability using the actual service identity. Do not widen permissions for everyone.

![The application user can read the restored 36041-byte sample](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-recovery-checkpoints-reread.png)

## 6. Time the browser check too

We started CARLOS on the isolated receiver. The [first service check ran too early](Service-startup). After the repeat passed we used an authorized account **from the restored clinic** and [opened the same letter](Demo-recovery-letter#on-the-receiver). The original blank installation’s sign-in details didn’t take us to the schedule.

| Time on 17 December 2026, UTC | What we recorded |
|---|---|
| 01:28:47 | Started the source stop and backup exercise |
| 01:29:21 | Source verification and staging complete |
| 01:30:01 | Receiver work under way |
| 01:32:25 | Repeat service check passed |
| 01:34:21 | Browser check repeated with the restored account |
| 01:34:50 | Both PDF downloads compared byte for byte |

**Elapsed time was 6 minutes 3 seconds**, including pauses for the operator. Package installation and preparing the source example happened earlier. The containers shared one physical host. This is a measurement of one small exercise, with no off-site recovery, log replay, live cutover or printer test. Keep the source protected and the receiver isolated until the responsible operator accepts the result.

[Check a backup on a second host](Restore-rehearsal) · [Open the same letter before and after a restore](Demo-recovery-letter) · [The service is active. Can staff sign in yet?](Service-startup) · [How much room does a recovery need?](Backup-sizes)

## When the original host is unavailable

A restore drill on the source can show that a database loads there. A second container can show that the files travel. Both containers in our exercise depended on one computer. Losing that computer would take both away.

For a timed outage exercise, start on an independent host using the protected copy and keys available away from the source. Keep it isolated from clinic traffic. Give one person responsibility for recording elapsed time and another for authorizing a switch.

| Mark the time when | Keep this evidence |
|---|---|
| The failed check is reported | First failure, last known successful save and the decision to suspend writes |
| The original is isolated | Who confirmed it can’t accept new activity and who authorized recovery |
| The receiving system is ready | Host identity, matched software and backup set, recovery point and uncovered interval |
| The operator can read the data | Counts, a known file’s digest and a read as the application user |
| An authorized workstation can open the file | A fresh login on the receiver, the expected record, a known appointment and the actual attachment |
| The clinic can return | Accounted-for changes, one approved write destination, named approvers and confirmation of the next backup |

![Browser PDF viewer opened from the restored training chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-moveopened.png)

Stop if the source can still take writes, the recovered file won’t open or the cutoff is uncertain. Resolve the discrepancy before authorizing re-entry. Record elapsed time to a usable workstation separately from the interval of data that still needs reconciliation. Our container timings cannot predict an independent-host recovery.

[Check work after a disruption](Downtime-and-return-to-service) · [Compare the receiving server](Receiver-checks)
