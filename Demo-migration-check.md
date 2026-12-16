# Rehearse an OSCAR19 import from receipt to first sign-in

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · A disposable blank receiver, operator access and a fictional source bundle.

**Start on the receiving side.** Start with [the migration handover](Migration-handover). **Keep the destination closed to sign-ins until import and verification are complete.** [Sign in](Signing-in-and-navigation) only when the operator releases the system for the workstation check.

**Experimental • Ontario • Ubuntu 26.04 • beta 11 candidate • carlos-ctl 1.5.2**

What should you expect between “we have the backup” and “the schedule opens”? We ran the packaged importer in an isolated container, using a fictional OSCAR19 source and a newly installed, empty CARLOS database. They were separate databases on the same disposable host. For commands and prerequisites, keep the [migration guide](Migrating-from-OSCAR19) beside this walkthrough.

## 1. Stop on the first verdict

The first source included LDAP authentication. Our assessment said **no-go**. The receiving assessment also reported unfamiliar columns. A successful file transfer doesn't change that verdict.

![Original source assessment with LDAP and a no-go verdict](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19first.png)

![Receiver assessment of that source with its own no-go verdict](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19hit.png)

We left that case stopped. The second exercise used a separate fictional configuration with local accounts and a matching manifest. Changing an authentication setting in a copied file cannot establish that a real clinic's accounts will work.

![Second bundle rechecked before its own assessment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19input.png)

This time the source reported **go-with-acknowledgements**. Two tables contained information without a matching destination. Three columns needed text review.

![Local-account source with two decisions outstanding](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19needs.png)

## 2. Check the actual receiver

The clean-target check examined 380 tables. Passing it depends on the expected seed data, as well as empty working tables. The practice clinic full of example charts would be the wrong destination.

![Preflight result showing the target passed the pristine check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-pristine.png)

The target preview surfaced four groups of findings. In this exercise 518 source table digests agreed. That comparison couldn't tell us whether the files were present.

![Receiver's four findings and conditional verdict](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19pre.png)

| Finding | What we checked in the practice copy |
|---|---|
| Archived forms | One row in `bed_demographic_status` and eight in `intake_answer_element`. Keep the archive in the recovery plan. |
| Character repair | Three text columns flagged. Compare the affected text with the original before accepting a conversion. |
| Unmapped columns | Read the adaptation ledger. One item awaiting a ruling was `lst_discharge_reason.id`. |
| Missing source document | The archive never contained `demo_missing_scan.pdf`. A notice could preserve the gap. It could not supply the scan. |

![Adaptation ledger naming the column that needs a decision](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19adapt.png)

![Filename and document number for the missing source attachment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19absent.png)

We checked the target again after the preview. Its patient count was **zero**.

![Target patient count after the dry run](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-emptyafter.png)

## 3. Run once and account for the differences

We stopped the application, retained the automatic backup and ran **import-o19** on the same reviewed inputs. The four decisions above applied only to this fabricated exercise. For a real transfer, record who has accepted each exception and why. A failed run has a [resume or rollback procedure](Migrating-from-OSCAR19#resume-or-roll-back-a-migration).

The real import exited successfully. In the run report, **1,169 table checks matched** and none differed. Reconciliation also found one orphan file. These are different checks.

![Row comparison and document reconciliation in the completed run report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19parity.png)

| Record type | Source | CARLOS | How we accounted for it |
|---|---:|---:|---|
| Patients | 4 | 4 | Same count |
| Appointments | 2 | 2 | Same count |
| Providers | 5 | 6 | The importer created a migration administrator |
| Documents | 3 | 3 | Two originals plus one notice |

![Source and receiver counts side by side before staging cleanup](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19tally.png)

We compared the two available PDFs directly against their bytes in the archive. They matched. Both fictional files used the same sample PDF, so we checked the filenames and document numbers too.

![Two independent archive-to-file comparisons and the resulting checksums](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19bytes.png)

The file listing explains the remaining difference. **o19-source-unavailable-3.pdf** is the notice. **demo_orphan_upload.pdf** is a file without a linked document or HRM row. Keep both findings in the handover.

![Missing source file, orphan upload and files actually restored](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19saved.png)

## 4. Review the settings before starting

Compare the derived fragment with the installed configuration in a private workspace. We counted the categories without printing the values. In particular, check what the receiver owns, what is translated, which items were dropped and anything still unknown.

![Settings categories and permissions on the generated fragment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-o19map.png)

We kept the isolated receiver's local settings and left external delivery disconnected. We didn't apply the source clinic's connection details. The final verification and **carlos-ctl check** passed after startup.

![Final verification and the post-start package check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-finalo19.png)

## 5. Open the first permitted session

We used the generated migration administrator through the normal first sign-in and reset screen. The schedule opened. The setup details stay on the protected receiver.

![Schedule after the migration administrator completed first sign-in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-migration-check-firstday.png)

**Keep the cutover on hold** if a required account or file hasn't been accounted for. Our practice report flagged an account without an active role and an expired login. The administrator's session says nothing about either person's access. Review the roles report, check the permitted accounts individually and retain the original archive and recovery point. This exercise stopped before clinic cutover or cleanup.

[What must arrive before an OSCAR19 import?](Migration-handover) · [Migrate from OSCAR19 to CARLOS](Migrating-from-OSCAR19) · [Check a backup on a second host](Restore-rehearsal)

## Check the result and finish

Keep the source and verification results. Release the rehearsal only for the checks shown here, then sign out. Do not switch production traffic.

[Workstation checks](Workstation-checks)
