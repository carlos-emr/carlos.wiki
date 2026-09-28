# Data import and export

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Move data into or out of CARLOS and check the results with your clinic team.

**For:** Technical staff coordinating data transfer with clinic administrators.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Define the transfer before moving data

Agree whether this is a clinic migration, a report export, or a single patient's requested record copy. Name the source and destination, authorized people, data categories, date range, identifiers, and accepted format. A printout or PDF of one chart is a different job from transferring a working clinic database. Use [Requests for patient records](Patient-record-requests) for the office workflow.

For a migration, inventory patients, encounters, documents, forms, results, medication history, and provider links. Check what the target release can import and what needs manual review. Rehearse with a protected copy, record counts and sample records, and test real clinic tasks on the destination. Agree a cutover time, what happens to work entered after the copy, and how to return to the source if verification fails.

> **SCREENSHOT NEEDED — OP-TRANSFER:** Capture a synthetic source-to-target reconciliation sheet and the release/2026.08 destination chart showing a matching patient, encounter, and document. Use only fictional records.

The project's migration tooling has specific scope and assumptions. Use a maintained release procedure for the exact source system; do not run a legacy database script on a live CARLOS database because its filename seems relevant. Protect exported files and record when temporary copies are removed.

## Related pages

[Prepare your clinic for CARLOS](Preparing-your-clinic) · [Reporting and data quality](Reporting-and-data-quality) · [Upgrades and migration](Upgrades-and-migration)

For the office workflow when someone requests a copy of a chart, see [Requests for patient records](Patient-record-requests).
