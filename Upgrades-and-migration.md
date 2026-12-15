# Upgrades and migration

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

An upgrade affects people who may be in the middle of care, even when the package change itself is short. Agree on a maintenance window and a way to tell staff when the system is available again. Before changing software or data, identify the exact build now installed and the exact build you intend to install.

## Migrate an OSCAR19 clinic

Use [Migrate from OSCAR19 to CARLOS](Migrating-from-OSCAR19) when the old clinic's database backup, documents, and `oscar.properties` are already on the new CARLOS server. The walkthrough explains `o19-preflight`, `import-o19 --dry-run`, the real import, manual settings review, validation, cutover, cleanup, and recovery. It includes the explicit acknowledgement needed when those three backups have no source content-digest file.

The experimental importer requires a fresh, unused CARLOS target with the matching province and no demonstration data. Keep the target unused until import: the installation guide's first-sign-in steps come afterward for this migration. Rehearse with a protected copy and review archive-only data and access changes before clinical use.

## Plan the change

Identify the installed exact version and the target release asset set. Read the target release notes, package guide, and database migration notes. Ask the clinic for a maintenance window and decide how staff will work during the interruption. Take a full backup, preserve credentials and configuration, and rehearse the change on a separate copy when the installation has important local customizations.

## Preserve clinic settings and the chart

1. Freeze edits and stop older nodes before switching. Keep the original `encryption.util.secret.key` and a durable external `AbandonOldChart=true` on every node. Historical rows no longer receive new notes or CPP updates. Rolling back to a reader of those rows could hide later chart changes.
2. Save `desannualreviewplannerrisk.xml` and `desannualreviewplannerriskchecklist.xml` from each deployed `decision/annualreview/` directory. Reconcile local edits with the clinic. Put approved copies in the dedicated `ANNUAL_REVIEW_CONFIG_DIR`, normally `/var/lib/carlos-emr/CarlosDocument/carlos/annual-review-config`. Include it in backups. Check **Edit Risk**, **Edit CheckList**, print and reopen on each node.
3. Preserve all `hide_prevention_stop_signs` rows with their IDs and providers. A custom selection can span several rows. An older reader can use only one. Verify visible and hidden reminders on a test schedule and avoid mixed writers. Never truncate a selection to fit a rollback.
4. Review [phone conversion](Phone-and-fax-review) and plan for PIN resets if an older version must read accounts converted to BCrypt. Keep verified recovery access throughout.

[Planner transfer and rollback](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/clinical-planner-upgrade.md) · [Chart cutover](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/modern-chart-cutover.md)

## Upgrade together

Download and verify the package set from the *same exact CARLOS release page*. The application and DrugRef versions match; from alpha16 onward the separate `carlos-ctl` package has its own version, supplied on that release page. Include the [matching ModSecurity packages](Installation-and-deployment#download-and-check-one-release) where required. In a clean directory containing only the verified package set, install the selected files together with `sudo apt install --no-remove ./*.deb`, using the [package guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) for the exact filenames and upgrade exceptions, including removal of the old renderer package when upgrading from alpha13 or earlier. The application and database schema move together. Do not substitute a WAR alone for a package upgrade or assume the old schema can serve a newer application. Finish and clean up an OSCAR19 import before upgrading its packages.

After apt finishes, run `sudo carlos-ctl check`. Verify sign-in, a chart, a saved form or PDF, a drug lookup if used, and each local connection with the clinic. Record the new version and any outstanding issue. If the upgrade fails, use the installed point-in-time restore procedure and the backup taken before the change; reversing packages alone may leave a newer database schema behind.

A data migration also needs a reconciliation of people, encounters, documents, and open work; a successful package upgrade check does not cover transferred records.

## Related pages

[Backups and recovery](Backups-and-recovery) · [Release notes](Release-notes)

[Data import and export](Data-import-and-export) · [Requirements and compatibility](Requirements-and-compatibility)
