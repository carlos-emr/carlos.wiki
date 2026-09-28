# Database and migrations

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Understand the database structure and how to change it.

**For:** Developers, testers, and contributors.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Understand the data before changing it

Look up the relevant model and DAO in the source tree, then inspect the matching schema migration. Structured chart data and uploaded documents are stored differently; a database change alone may not cover files or generated PDFs. Write down the records a clinic task reads and writes before adding a column or changing a query.

CARLOS uses Flyway migrations. Add a new migration following the numbering and province rules in [database schema management](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/database-schema-management.md). A migration already published in a release is checksum-frozen. Do not edit it; add a new migration for the correction. Test a fresh database and an upgrade from the previous supported state, including data already present. On a package installation, `sudo carlos-ctl db-info` and `db-validate` report schema state; `db-migrate` changes it and requires a backup.

> **SCREENSHOT NEEDED — DEV-DB:** Capture an editor view of the release/2026.08 migration directories and one short migration header, with a synthetic `db-info` result. Show common and province-specific paths without database credentials.

A failed migration needs investigation of the exact error and a recovery plan. `db-repair` changes migration history; it is not a general fix for data that did not migrate.

## Related pages

[Testing and quality](Testing-and-quality) · [Upgrades and migration](Upgrades-and-migration)
