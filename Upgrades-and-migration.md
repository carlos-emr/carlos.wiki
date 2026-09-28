# Upgrades and migration

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Upgrade CARLOS or move an existing installation to another server.

**For:** System administrators and junior technical staff.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Plan the change

Identify the installed exact version and the target release asset set. Read the target release notes, package guide, and database migration notes. Ask the clinic for a maintenance window and decide how staff will work during the interruption. Take a full backup, preserve credentials and configuration, and rehearse the change on a separate copy when the installation has important local customizations.

## Upgrade together

Download and verify all selected companion packages from the *same exact version*. Install them in one `sudo apt install --no-remove ./<package>.deb ...` command, using the [package guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/install-deb.md) for the exact filenames and upgrade exceptions. The application and database schema move together. Do not substitute a WAR alone for a package upgrade or assume the old schema can serve a newer application.

After apt finishes, run `sudo carlos-ctl check`. Verify sign-in, a chart, a saved form or PDF, a drug lookup if used, and each local connection with the clinic. Record the new version and any outstanding issue. If the upgrade fails, use the installed point-in-time restore procedure and the backup taken before the change; reversing packages alone may leave a newer database schema behind.

> **SCREENSHOT NEEDED — OP-UPGRADE:** Capture synthetic before and after About-page build identity plus the final `carlos-ctl check`. Keep the exact version visible and credentials hidden.

## Related pages

[Backups and recovery](Backups-and-recovery) · [Release notes](Release-notes)

[Data import and export](Data-import-and-export) · [Requirements and compatibility](Requirements-and-compatibility)
