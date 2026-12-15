# Import a CDS transfer and reconcile the charts

[Home](Home) / [Running CARLOS](System-administration) / [Data transfer](Data-import-and-export)

Use this route for a structured Clinical Data Set transfer with a registered source contract. For a database dump with an associated document archive and properties, see the separate [OSCAR19 procedure](Migrating-from-OSCAR19). An individual request for copies normally starts with [records disclosure](Patient-record-requests).

## Prepare a rehearsal

1. Have the sender confirm the source profile, patient list, categories, exclusions, relative attachment paths, original manifest and audit evidence. Supported inbound profiles are `pcon-2024-02` and `omd-5.2`. The schema alone cannot identify the agreed contract.
2. Preserve the original encrypted delivery and checksums. Use approved tools in private storage to decrypt and verify it. Keep credentials apart from the transfer. The browser takes XML or ZIP. Use one ZIP retaining the original relative paths for a batch with attachments.
3. Rehearse on an isolated target. Back up the database, document and upload stores, durable CDS state and protected keys consistently. Test the restore. Retain the matching application, dependencies, Java 25 runtime, time zone data and policy for recovery.
4. Keep admissions off until the source, private paths, provider scope, operator delegation, maintenance controls and clinical time zone are configured. Match the JVM zone ID exactly. Provision and escrow the separate native baseline witness key. The package does not supply this automatically. See [configuration](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-import-configuration.md).
5. Drain old nodes, background tasks, feeds and external writers. Confirm the [maintenance procedure](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-maintenance-admission.md) with the operator. An application flag cannot stop unrelated database clients.

## Preview and execute separately

Open **Administration → Data Management → Demographic Import** with authorised administrator or delegated CDS import write access and the required patient scope. The paired CLI is `carlos-ctl cds-import` and needs its own delegation. Record the exact settings, including facility, provider and identity decisions. Existing-chart merge starts off.

- Review the discovered XML files, attachments and byte totals separately from patient counts. Keep incomplete or unreadable entries on the discrepancy list. If disk reserve stops an upload, restore capacity and continue the existing upload.
- Run the preview. **DRY_RUN_COMPLETE** means the plan is sealed without clinical writes. Resolve schema, identity and storage findings before accepting execution.
- Keep the run ID. After a lost response, inspect that run before submitting anything again. Compare committed, prior, pending, failed and held occurrences with the source. An accepted upload or a running worker cannot establish completeness.

## Reconcile each exception

| Record | Compare with the original |
| --- | --- |
| Identity | Issuing authority, health number, exact name, date of birth and merged-chart links. |
| Medication | Current or historical status, directions, prescriber, substitution, private notes and source author. Imported history cannot authorise a renewal. |
| Prevention | Completed, refused or unknown state and actual date precision. A year-only entry must stay distinguishable from an exact January 1 event. |
| Notes and consent | Unknown author or time, date-only entries, repeated contacts and unset consent. |
| Results and documents | Original file, readable pages, flags, status, comments and access restrictions. Imported review history cannot serve as a new local signature. |

Keep affected charts closed while a hold remains. **Cancel** stops cooperatively and retains committed work. Never clear a hold by deleting the run directory or changing database rows. Preserve the recovery evidence and use the [recovery runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-import-recovery-runbook.md). Require both technical reconciliation and a clinical review before reopening access.

[Import operator guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-import-operator-guide.md) · [CDS export](CDS-export-and-handoff) · [Backups](Backups-and-recovery)
