# Data import and export

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Moving data is a clinic project as well as a technical one. Before writing a file or running an import, decide which records are in scope, who will review them, and how staff will work during the cutover. A small sample that includes difficult records often tells you more than a large count of easy ones.

## Transfer patient records in CDS format

Start in **Administration → Data Management**. In our beta11 installation the menu labels are **Demographic Export** and **Import New Demographic**. The second opens the page titled **Demographic CDS Import**.

![Data Management with Demographic Export and Import New Demographic at the top](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-data-transfer-menu.png)

For the outbound workflow, open **Demographic Export** and look for the **CDS 5.2 export (runs in the background)** link at the top. The patient set and export template controls below belong to the other export form.

![Demographic Export with the link to the background CDS 5.2 export](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-data-transfer-link.png)

Use [CDS export and handoff](CDS-export-and-handoff) for the sending clinic and [CDS import and reconciliation](CDS-import-and-reconciliation) for the receiving clinic. Agree on identifiers, attachments, exceptions and outstanding work before exporting. Arrange a secure receipt and compare representative records on both sides before closing the transfer. For disaster recovery use a [complete backup](Backups-and-recovery).

## Import an OSCAR19 clinic from existing backups

Follow [Migrate from OSCAR19 to CARLOS](Migrating-from-OSCAR19) for the complete `carlos-ctl` walkthrough, starting with a database dump, documents backup, and `oscar.properties` already on the new server. It covers file formats, a missing source-digest file, assessment, dry run, import, translated settings, access review, document checks, and recovery.

This built-in importer is experimental and requires an unused CARLOS installation with the matching billing province. It preserves some removed-module and clinic-specific data as archives without a CARLOS screen; review the assessment with the clinic. It does not synchronize later changes between the old and new systems.

## Define the transfer before moving data

Agree whether this is a clinic migration, a report export, or a single patient's requested record copy. Name the source and destination, authorized people, data categories, date range, identifiers, and accepted format. A copy assembled from one patient’s chart sections is a different job from transferring a working clinic database. Use [Print Notes and chart sections](Patient-record-requests) for the office use of chart printing.

For a migration, inventory patients, encounters, documents, forms, results, medication history, and provider links. Check what the target release can import and what needs manual review. Rehearse with a protected copy, record counts and sample records, and test real clinic tasks on the destination. Agree a cutover time, what happens to work entered after the copy, and how to return to the source if verification fails.

The project's migration tooling has specific scope and assumptions. Use a maintained release procedure for the exact source system; do not run a legacy database script on a live CARLOS database because its filename seems relevant. Protect exported files and record when temporary copies are removed.

Include attachments, relationships, and open work in the reconciliation, not only patient counts. Have the people who use those records check representative examples before the destination becomes the working system.

## More illustrated guides

- [Save a group of patients from a report](Patient-sets)
- [Is a saved query the same as a patient set?](Tip-query-or-set)

## Related pages

[Prepare your clinic for CARLOS](Preparing-your-clinic) · [Reporting and data quality](Reporting-and-data-quality) · [Upgrades and migration](Upgrades-and-migration)

For the office workflow when someone requests a copy of a chart, see [Print Notes and chart sections](Patient-record-requests).
