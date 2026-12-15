# What was checked for beta11

[Home](Home) / [Release notes](Release-notes) / [Maintenance checklist](Documentation-roadmap)

**Review date** 15 December 2026 · **Target** CARLOS 2026.08.0-beta11 · **Source** [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a)

This record describes a documentation review on a pre-release build. Check the tag, release artifacts and local configuration before relying on a procedure for a different installation. A task described in this manual may be based on a source review alone. The tables below identify what ran.

## Build and installation

| Check | Result and scope |
| --- | --- |
| Application | WAR built with Java 25 and Maven on the prepared build host. A separate targeted run passed **1,738 tests**, with zero failures, errors or skips. Areas included the Master Record, appointment statuses, note locks, ChartSpace, ticklers, prevention, allergy shortcuts and phone numbers. |
| DrugRef | Version 1.0.2, pinned revision `bae19b0127a9`. Maven reported 624 tests, 14 skipped, no failures or errors. |
| Administration tools | [carlos-ctl 1.5.2](https://github.com/carlos-emr/carlos-ctl/blob/4d2d2e95b025fbd4eca8677a108957a0dd70ec67/docs/carlos-ctl.md) built from the pinned fallback source. Package tests reported 2,471 cases, 281 skipped and no failures. |
| Ubuntu packages | Built and installed the EMR, DrugRef, CLI and matching ModSecurity runtime and development packages (3.0.17) in separate Ubuntu 26.04 amd64 build and installation containers. |
| Installation | Ontario schema, English, synthetic demo data, local self-signed HTTPS, systemd and no external network. The first-login reset succeeded. `carlos-ctl check` passed after installation and again after the backup drill. |
| Recovery | `carlos-ctl backup full` produced database, binary log and file snapshots. `backup verify` passed its scratch database restore. `backup status` confirmed the times. The local repository and this drill cover only part of [disaster recovery](Backups-and-recovery). |

### Differences from a published build

The application and DrugRef Debian packages carried a local `2026.08.0~beta11+wikidemo1` version. The Ubuntu packaging build used prebuilt WARs, staged dependencies and the pinned browser. Build dependency checking was skipped at the packaging step. The separate installation used preselected installer answers and locally cached packages.

The full national address archive was unavailable to this builder. A disposable packaging copy used the project’s index writer with **one invented address**. The address dialog returned that result and filled the unit and street in the unsaved editor. This checks the interface and fixture path only. It provides no evidence of national coverage, build size or real-world match quality. The test packages are unsuitable for distribution.

The installation reported container limitations for AppArmor and local-only backups. Review the deployed host independently. No public certificate, off-site restore or complete failover was exercised.

## Browser workflows

Playwright used the packaged Chromium **161.0.8214.0** through the local HTTPS front end. The project’s [validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md) supplied the fictional fixtures. The run selected individual workflows, with a separate capture pass for the [illustrations](Screenshot-capture-queue).

| Area | Checks that passed in the first selection |
| --- | --- |
| Schedule | Application health routes, schedule links, appointment booking, time and reason changes, receipt, status, cancellation and deletion on disposable records |
| Chart | eChart opening and paging, draft recovery after an interruption, signed note, amendment and revision history |
| Clinical work | Drug search, renewal with no substitution, custom allergy creation, amendment and archive, consultation creation, prevention recall report |
| Office work | Document upload and routing, tickler creation and updates, eForm rendering, saved demographic queries, Ontario OHIP simulation and local claim file generation |

The first selection had **16 passes, one failure and no skips**. The `master-record-tabs` check stopped at a browser response-header assertion. Do not count that check as passed. Separate Playwright observations confirmed the Master Record display, **Show all fields**, **Edit** and the address picker. They do not cover every tab.

The second selection had **six passes, the same failure and no skips**. Across the two selections **22 of 23 distinct checks passed**. The six additional passes covered these behaviours.

| Project check | Evidence |
| --- | --- |
| `lab-report-pagination` | All 60 fixture results were present across eight rendered pages. |
| `patient-search-dob` | Full and partial dates and wildcard searches were accepted. |
| `prevention-add-data` | The popup distinguished configured and unresolved prevention types. |
| `measurement-group-entry` | Vitals were saved, inserted into the note and visible in history. Archiving removed the selected measurement from the group. |
| `demographic-address-phone-history` | Dated address and separate phone histories retained the expected values and extensions. |
| `master-record-full-values` | Read, edit and unchanged save preserved the fixture’s field values. Saving and clearing a banner alert worked at the tested widths. |

The application reported `2026.08.0-beta11` with the local Debian build number. The service reported no automatic restarts. The separate DrugRef update screen check left the actual dataset rebuild disabled.

## Documentation checks

The manual’s page links and section anchors were checked locally, including reachability from Home, Contents and the sidebar. Source file links were compared with the pinned trees. A local Markdown preview in Chromium at 390 and 1,240 pixels checked the headings, collapsible navigation, link text, images and page widths. GitHub supplies its own styling.

## Source review and limitations

Guidance also draws on the project’s [technical notes](https://github.com/carlos-emr/carlos/tree/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs), page templates, application actions, automated scenarios and packaging files. The [property reference](Carlos-properties-reference) was compared with the 334 distinct active keys in the bundled file. The effective values on a clinic server can differ.

- Screen captures establish appearance. Some views were opened directly. A picture of a form or empty queue provides no evidence that a send, submission or transfer succeeded.
- The review did not qualify BC billing, real payer submissions, external fax delivery, production lab and hospital feeds, national address data, or provincial and third-party services.
- The migration and CDS guides require a separate rehearsal and reconciliation. A full upgrade, restore of all files to a replacement host and multi-provider acceptance review were outside this run.
- This review cannot establish clinical suitability, regulatory compliance or release readiness. Complete the [local readiness work](Preparing-your-clinic) before clinical use.

[Build a package set](Package-build-and-validation) · [Tests and quality](Testing-and-quality) · [Report a difference](Help-and-support)
