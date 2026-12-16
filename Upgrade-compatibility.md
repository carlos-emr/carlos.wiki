# Check compatibility before upgrading

[Home](Home) / [Upgrade CARLOS](Upgrades-and-migration) / Before the maintenance window

**Before a version change** · [See both package versions in a rehearsal](Upgrade-comparison) · [Record the starting point](Upgrades-and-migration#record-the-starting-point)

Use your **installed** version and local settings to choose the relevant checks. Record each decision in the change plan. Repeat the file inventory after writes stop so the last edits are included.

## Imports in progress

| Condition | Before upgrading |
| --- | --- |
| OSCAR19 transfer in progress | Finish the import and required [validation and cleanup](Migrating-from-OSCAR19). The administration package checks for an active import. |
| CDS run holding patients or keeping maintenance open | Identify the run and check its status on the current release. Finish and reconcile it before upgrading. A newer engine cannot resume a run begun by the old one. |
| Import stopped or unable to finish | Keep clinical access closed. Use the [CDS operator guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-import-operator-guide.md) for supported recovery and audited closure. Have the data lead review partial writes. Closing a run releases holds without undoing its clinical data. |

For example, replace both placeholders with the provider and run identifiers in the import record.

```text
sudo carlos-ctl cds-import --provider <provider-id> --status <run-id>
```

A failed database connection can prevent the package from checking holds. Confirm import status independently if the pre-install check could not read the database.

## Older package layouts

| Starting point | Action for the beta11 package set |
| --- | --- |
| Current CARLOS with DrugRef | Include both matching application packages and the release's `carlos-ctl`. Use the standard [verification and simulation](Download-and-verify-packages). |
| DrugRef intentionally absent | Leave its file and checksum out. Add `--no-install-recommends` to both commands below. Never omit an installed DrugRef to resolve a version conflict. |
| 2026.08.0-alpha15 or earlier | The CLI used to be bundled. Include the separate `carlos-ctl` file in the **same transaction**. |
| alpha14 through alpha17 with an empty transitional renderer | Leave it in place. Keep `--no-remove`. |
| alpha13 or earlier with a real standalone amd64 renderer | Read the one removal exception below. If this also predates the CLI split, both instructions apply. |

For an installation deliberately **without DrugRef**, preview with `sudo apt-get -s install --no-remove --no-install-recommends ./*.deb`. At [the actual upgrade step](Upgrades-and-migration#upgrade-together) use `sudo apt install --no-remove --no-install-recommends ./*.deb`.

### Standalone renderer only

Check the installed package using `dpkg-query -W carlos-emr-eform-renderer`. For an old installation with the real separate renderer, simulate with `sudo apt-get -s install ./*.deb`. Continue only if **the sole proposed removal is `carlos-emr-eform-renderer`** and all other changes are approved.

After the [final backup](Upgrades-and-migration#freeze-writes-and-back-up), use `sudo apt install ./*.deb` for this case only. Review the proposal again before accepting. The package moves the render token from `render-browser.env` to `renderer.env` in `/etc/carlos-emr/`. Check `carlos-emr-render-browser.service` and open a rendered PDF. Purging the old package later can trigger another restart.

## Unattended configuration and database names

- **Ports.** Before unattended upgrades, review the retained debconf answer to `carlos-emr/stop-port-conflicts`. A previous Yes can allow a future unattended configuration to stop conflicting services. Review [the interactive choice](Installer-questions#if-another-service-uses-port-80-or-443) and the [package instructions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) before running automation.
- **Older default schema.** An eligible installation still using the old stock database name `oscar` can be renamed to `carlos` during package configuration. Explicitly customized names are preserved. Compare the actual schema, `CARLOS_DB_NAME`, `CARLOS_BACKUP_DB_NAME`, backup status and any site reports or scheduled jobs after the change. If the rename was deferred, follow the package warning and [operator instructions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian). Do not create an empty replacement or merge two populated schemas.

## Preserve clinical configuration

### Chart and application key

Protect the active external `carlos.properties` and its original `encryption.util.secret.key` separately. On Debian the usual file is `/etc/carlos-emr/carlos.properties`. Account for any service-user override. Keep **`AbandonOldChart=true`** effective in the final loaded external file on every node, including during rollback.

Startup can append a final true entry. If it cannot persist the setting, have an administrator correct the indicated file. Historical eChart rows no longer receive new notes or cumulative patient profile changes. A reader using only those rows would hide current information. [Chart cutover and rollback](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/modern-chart-cutover.md)

### Annual review

1. Save `desannualreviewplannerrisk.xml` and `desannualreviewplannerriskchecklist.xml` from each old deployed `decision/annualreview/` directory. Record checksums and separately preserve copies in `DOCUMENT_DIR` and any existing override directory.
2. Have the clinic reconcile differences with the old packaged defaults. Put approved, customized files under their original names in `ANNUAL_REVIEW_CONFIG_DIR`. The usual Debian location is `/var/lib/carlos-emr/CarlosDocument/carlos/annual-review-config`.
3. Keep this directory separate from the deployed application, uploads, fax and import areas. Provide exclusive service-account write access and include it in backups. Shared deployments need locking and atomic replacement.
4. Check **Edit Risk**, **Edit CheckList**, printed output and reopening on every node with a test record. For rollback capture all later edits and prepare compatible copies for each old deployment.

### Prevention notifications

Export **all** `property` rows for `hide_prevention_stop_signs` with IDs and providers. Record which reminders should appear. No row or `false` enables all reminders. `master` hides all. Bracketed names suppress selected types.

A selection may span several 255-character rows. Keep old writers offline. Compare the entire selection after migration and test both visible and suppressed reminders on the day sheet. Older readers can handle only one value. If the approved selection cannot fit, pause rollback for clinical review. Never truncate the list. [Planner and reminder instructions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/clinical-planner-upgrade.md)

## Configuration changes to review

| Area | What to check |
| --- | --- |
| Local configuration | Review merge differences and new examples in `/usr/share/carlos-emr/skel/`. Keep protected credentials and site-specific overrides. |
| nginx | A customized `/etc/nginx/conf.d/carlos-emr-limits.conf` can stay. Review the new `carlos-emr-site-http.conf` and any generated `carlos-emr-limits-missing.conf`. The latter is regenerated. Compare custom zones and the client address key with the shipped example. Run `sudo nginx -t` before reload. |
| Database pool | Configure can remove a single old `db_remove_abandoned_timeout=15` when it verifies that 360 seconds will apply. Duplicate definitions, custom values and service-user overrides need review. Check the effective value if configure warns. |
| Contact numbers | Agree who will work through [Phone numbers to review](Phone-and-fax-review) and confirm important fax destinations before resuming sends. |
| Logins | Older readers may reject PIN hashes converted to BCrypt. Test named administrator access and plan supervised resets for an older release. |
| Integrations | Check approved access, endpoint behaviour, background jobs and delivery receipts in isolation. Assign someone to reconcile each queue after reopening. |

[Return to staging and rehearsal](Upgrades-and-migration#stage-and-rehearse) · [Package upgrade rules](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#upgrades) · [Operator manual](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian)
