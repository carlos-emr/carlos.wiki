# Which server am I checking after a move?

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

Keep the working source separate from the receiving copy. Write the source and receiver labels on the [move worksheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Receiver-checks.pdf). Keep real data inside your approved environment. These are three different exercises.

## Importing from OSCAR19

Use the [source inventory](Migration-handover) and the [import guide](Migrating-from-OSCAR19). Check the package selections on the receiver. Do not open a training session there or add sample patients. Follow the importer’s own requirements even if a separate count looks right.

![Training receiver with demonstration data off and zero patients before import](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-demoempty.png)

Compare the assessment, preview and actual verification results. The [worked example](Demo-migration-check) had a missing source file. A row count alone couldn’t explain it.

![Summary from the practice migration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19tally.png)

![The missing document in the practice comparison](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19absent.png)

Only when verification and the operator allow it, check the first account on the receiving installation. Record unresolved differences before any switch.

## Restoring a CARLOS backup elsewhere

Use the [restore rehearsal](Restore-rehearsal). Check software compatibility, local settings and the matching file store. Keep external services isolated. On the recovered chart open a file whose original you can compare. A link in a list only proves that a row is there.

![The package comparison on the second host](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostbuild.png)

![Document list on the restored training chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-movelist.png)

![Comparison of the returned file with its reference](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-restore-rehearsal-hostpdf.png)

Keep one writable system of record. Decide how to handle writes before any cutover or fallback.

## Updating in place

The [upgrade guide](Upgrades-and-migration) keeps the database and existing configuration. Capture the last write, backup reference and current versions before package work. Repeat the same checks on the same fictional examples after the update. [If installation paused, identify the stage](Demo-upgrade-stop) before trying to recover.

![Before and after counts and document comparison on the upgrade rehearsal](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-rescompare.png)

If the result differs, keep access closed and [follow recovery](Upgrade-recovery). Once checks pass, use the [workstation checklist](Workstation-checks) with the operator.

[What must arrive before an OSCAR19 import?](Migration-handover) · [Check a backup on a second host](Restore-rehearsal) · [Compare an upgrade before reopening CARLOS](Upgrade-comparison)
