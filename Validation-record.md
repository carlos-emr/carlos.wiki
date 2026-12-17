# What was checked for beta11

[Home](Home) / [Release notes](Release-notes) / [Maintenance checklist](Documentation-roadmap)

**Target** CARLOS 2026.08.0-beta11 · **Source** [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a)

This record describes a documentation review on a pre-release build. Check the tag, release artifacts and local configuration before relying on a procedure for a different installation. A task described in this manual may be based on a source review alone. The tables below identify what ran.

## Current results and open questions

Start here if an earlier example differs from your screen. The latest checks used **Ubuntu 26.04.1**, **2026.08.0~beta11+wikidemo1**, **carlos-ctl 1.5.2**, Chromium and fictional records. We repeated selected actions on the two isolated installations. We left the original application and test sources unchanged. A result for one template, province or permission set has a limited scope.

**Who can check this?** The last column suggests a reviewer and the next comparison to make on a matching copy.

### Differences to keep visible

| Where | What we could repeat | What still needs checking |
|---|---|---|
| [Invoice List, BC](Demo-bc-sequences#can-i-see-the-difference-again) | Twice the first invoice linked **0000101** with one visible line. The fixture contained two and expected **0000102**. The other invoice matched. | **BC billing maintainer** · Confirm the intended sequence and detail selection before interpreting the count. |
| [Accounting Reports, BC](BC-report-balances#does-the-spreadsheet-show-the-same-balance) | The same signed adjustment led to **11.24** in Invoice and A/R, both PDF and CSV. The test expects **8.78**. | **BC billing maintainer** · Review the sign convention with the maintainer. We kept capturing after the original failed assertion to compare all four outputs. |
| [PDF Label, Ontario](Demo-label-text#what-changes-the-provider-line) | On two fictional records, a blank provider gave **Dr. null**. With a provider, the same layout gave a name on both records. | **Label maintainer** · Establish the intended blank-field presentation. The comparison used a PDF viewer and text extraction. |
| [Upload & Add, both](Tip-report-upload) | Desk pair XML returned **403** again on both. The exact new title was absent. A shorter search found the existing membership report. | **Report administrator** · Identify the reason for that file’s refusal before retrying. Older successful imports used other files or conditions. |
| [Desk receipt, Ontario](Demo-receipt-check#what-did-download-add) | Choosing **Download** twice returned two PDFs. The matching form count went 2 → 3 → 4 while the chart document count stayed at one. | **eForm maintainer** · Check the template’s save behaviour. Don’t assume a download leaves every list unchanged. |
| [Imported signatures](Tip-missing-signature) | Source and release note review. Some older pad references can survive a save but cannot render. | **Migration lead** · Include a known original and generated output in a protected migration rehearsal. |

### Browser checks that need context

| Check | Last observed result | Limit or next comparison |
|---|---|---|
| [First sign-in on an empty target](Demo-first-session) | Sign-in and empty Search worked. A separate test stopped later at a DrugRef patient search with HTTP 500. | **Application maintainer** · Repeat the later search on an empty receiver. The demonstration data and upgrade checks used different databases. |
| [Verification code](Verification-code) | An immediate attempt was refused. Setup and a later sign-in succeeded on the disposable profile. | **Account administrator** · Check the actual verification prompt. Device replacement still requires authorized help. |
| [Idle windows](Demo-session-ends#what-if-i-just-stop-working) | We set `INACTIVITY_LIMIT_MINS` to 5 on the isolated Ontario copy. After 321 seconds without user input we refreshed the schedule. At 330 seconds Search, Appointment History and the schedule were still open. | **Application maintainer** · Check the effective setting and background activity before drawing a conclusion about the timeout. The original configuration was restored. |
| [Staff handover](Demo-staff-handover#verify-the-login-separately) | A past expiry date persisted. In a separate example an inactive provider still owned an active task. | **Account administrator** · Verify access has ended on the affected account, including any open session. The saved date alone doesn’t show that. |
| [Messenger attachments](Messenger-attachments) | Seven functional steps passed again. The full run still reported an aborted script request. | **Messenger maintainer** · Keep the browser failure open separately from the stored attachment check. |
| [Dashboard](Demo-dashboard#why-did-the-second-dashboard-check-stop) | The original second-window wait timed out. Closing the earlier window exposed a text comparison of 3.0 against 3. | **Test maintainer** · A focused repeat comparing numeric values passed both defaults, the five-row export and provider switching. Retain both differences in the original test. |
| [eForm group](eForm-groups#did-the-group-selection-finish) | Immediate selection check failed. Waiting for the panel gave one correct selected group and member. | **Test maintainer** · Repeat with a check for the expected heading and contents. |
| [Template selection](Demo-receipt-check#what-about-print-and-download) | Automatic selection opened a blank page again. Selecting the Desk receipt explicitly passed the toolbar checks. | **eForm maintainer** · The toolbar test intercepts printing and saving. The actual Download comparison is separate. |
| [Practice counter](Measurement-plots#did-the-new-count-reach-history) | A later submission closed the window. History and the stored row showed the fourth value. | **Measurement maintainer** · The earlier unconfirmed response didn’t recur. Its cause remains unknown. |
| [Group selection, BC](Validation-record#what-needs-another-check) | Save-first guidance passed. The two-window test again stopped because the selection did not match the expected program, entry and window context together. | **Program administrator** · Isolate the three comparisons. No claim about saving a group entry follows from this check. |
| [Custom print, BC](Flowsheet-settings) | Seven selected customization steps passed, including the print list and preview. | **Forms administrator** · This doesn’t cover the separate missing configured item or physical output. |
| [Clinic filters, BC](Site-filters#tickler-manager) | All three filtering steps passed with multiple sites enabled. The wider routing test still timed out waiting for a Master Record window. | **Site administrator** · Keep the later window check separate from the earlier, successful recipient comparisons. |
| [Earlier observations](#what-needs-another-check) | Phone punctuation, a missing configured item and wider billing setup still require separate comparisons. | **Application maintainer** · See the original exercise for the affected configuration. No new conclusion about those cases. |

### Repeated checks that passed

- [Two edits](Demo-two-edits) preserved the new phone after reopening the current record. Cancelling the overwrite left the stored values alone. Accepting it on the disposable copy cleared the phone.
- [Repeated submissions](Demo-repeat-save) created one stored item per test case. [Overlapping appointment windows](Demo-held-slot) hid and restored the booking controls. We restored the original locking setting afterwards.
- [Linked records](Demo-linked-records) showed both numbers in the header, one in schedule Search and both selectable after unlinking. [Staff access](Demo-staff-handover) checks covered a role added and removed, a saved expiry setting and a task retaining an inactive assignee.
- [Log Out and service interruption](Demo-session-ends) both returned the schedule to Sign in. Search closed along with Appointment History on logout and the Master Record on restart. Forty automated tests passed using simulated elapsed times. The [timed browser check](Demo-session-ends#what-if-i-just-stop-working) still needs investigation.

![Inactivity policy test output with forty passes and no failures or skipped cases](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-inactivity.png)

- The three Node test files for booking visibility, recurrence and eForm print decisions passed **31 tests**. [Repeat the six-test starting point](Development-environment#run-a-focused-test).
- We reread the five Debian headers and hashes and ran **carlos-ctl check** successfully on both installed candidates. AppArmor and local-only backup notes still apply. The [original build and upgrade evidence](#build-and-installation) describes the installation runs.

### What awaits a release

The public release lists still stopped at **CARLOS beta 10** and **carlos-ctl 1.5.1**. The beta 11 tag and matching download set weren’t available. [Repeat the release matrix](Package-build-and-validation#when-the-release-appears) with the complete national address index before release sign-off. A [timed recovery without the source computer](Recovery-checkpoints#when-the-original-host-is-unavailable) is a separate exercise.

The sections below retain the earlier results, including attempts that later succeeded under different conditions.

## Office and recovery checks

We used the Ubuntu 26.04.1 installations and the local Debian build `2026.08.0~beta11+wikidemo1` from the revision above. We checked both Ontario and BC and installed a fresh Ontario receiver on an isolated network. All examples used fictional data. These are **candidate checks**. The release tag and published packages still need their own comparison.

| Area | What was checked | Result or limit |
|---|---|---|
| [Sign-in](Verification-code) | Enabled MFA on a disposable account, completed setup and signed in again. | A separate immediate verification attempt was refused. A later sign-in succeeded. We didn’t test device replacement. No private values or setup codes are pictured. |
| [Clinic notice](Account-agreement) | Saved two weeks, reopened the settings and toggled the agreement before login. | The wording and setting persisted. Expiry wasn’t timed. |
| [Language](Browser-language) and [keys](Keyboard-on-schedule) | Opened sign-in, schedule and search in five browser language profiles. Ran the stock schedule keyboard check. | All 13 keyboard steps passed in Chromium. Some labels stayed in English. |
| [Clinic differences](Clinic-screen-differences) | Opened Master Record and history on both copies with the initial login and with a second doctor-only login. | Different billing links persisted across both logins. Local records and menus only. |
| [Inbox](Demo-document-handoff) | Uploaded one practice PDF from a second staff profile. Reopened it with the receiving account. | Sender 0, recipient 1. Document still unassigned. |
| [Messenger](Messenger-attachments) | The seven functional steps passed, including a stored-file byte check. | The full run **failed** on a browser script request with `net::ERR_ABORTED`. |
| [Ontario reports](Demo-ontario-history) | Three report-centre steps and seven payment-status steps with screenshots. Repeated payment check on the restored practice copy. | Status, invoice number and payment agreed across the local views. |
| [BC reports](Demo-bc-report-pdfs) | Five spreadsheet checks passed. Five report-type steps passed before the balance check failed. | The [PDF showed 11.24](BC-report-balances) where the test expected 8.78. The [separate sequence check](Demo-bc-sequences) again showed 0000101 where the test expected 0000102. In a follow-up the first detail window displayed one of two expected lines. These results remain unresolved. |
| [Label files](Demo-label-text) | Seven available outputs generated. One optional layout was unavailable. Compared text, size and appearance of four PDFs. | The general label still contained `Dr. null`. No physical printing. |
| [Report upload](Tip-report-upload#what-we-saw-on-two-practice-copies) | Repeated a local XML upload on each installation. Searched for the new title and an existing one. | Both showed **403 Forbidden**. Neither list showed the proposed new title. |
| [Other browser checks](#other-browser-results) | Six steps passed for an existing measurement group. Ran selected dashboard and eForm group checks. | The existing group check doesn’t cover custom measurement creation. Two browser paths stopped as detailed below. |
| [Recovery](Recovery-checkpoints) | Checked source backup, restored matching database and files, compared four row counts and 14 PDFs and reopened one letter. | All counts and file comparisons agreed. A repeated startup check passed. The receiver’s later backup drill passed. No live switch or off-site test. |
| [Developer exercise](Developer-booking-test) | Read one booking and one document against the restored database and opened the PDF. Ran two Node test files. | 12 passed on the pinned revision. 13 passed with one additional local test in a separate checkout. |

The guides use these observations alongside [the latest repeats](#current-results-and-open-questions). The sections below describe earlier exercises on other copies. A passed step in one exercise doesn’t close a failure in another. No external service or live payer was part of this round.

### Other browser results

The dashboard opened and its plotted counts matched the local query. A later drill-down check expected another window and timed out at 20 seconds. The picture shows the graph we reached.

![Practice indicator panel with three graphs before the later window check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-validation-record-zdash04.png)

The eForm group administration check displayed the group but didn’t confirm selection after clicking it. We stopped there. [Filtering saved forms](Demo-form-groups) is a different exercise.

![Practice group listed on the administration screen before selection could be confirmed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-validation-record-zgrp03.png)

## Sign-in and walkthrough review

We checked the path from a clinic address to **Log Out** on three [Ubuntu 26.04 training installations](Developer-training-install). All used the local Debian candidate `2026.08.0~beta11+wikidemo1` from the revision above. **About** showed `2026.08.0-beta11` and the local package suffix. The beta11 release tag was unavailable at review time. These installations used fictional data and had no connection to a live clinic.

| Where we looked | What we saw |
| --- | --- |
| [New Ontario installation](After-installation), demo data off | The service check passed. We saw the first password change, completed it privately and signed in again. The day sheet opened, Patient Search found no Example-Robin record and Log Out returned to Sign in. The password pictures show empty fields. |
| [First-session exercise](Demo-first-session) | An empty search could be closed without opening a record. On the empty installation a separate automated first-login check stopped later in the DrugRef patient search. The request returned HTTP 500 and the check timed out waiting for `#searchString`. That check remains incomplete. |
| [Ontario and BC practice copies](Developer-screen-tests) | Both service checks passed. Four unmodified Playwright checks passed all 28 steps. Ontario covered appointment search history and note browser controls. BC covered invoice status filters and accounting reports. |
| [Two-record exercise](Demo-local-pair) | We added the fictional pair on BC. Local numbers differed between installations. The built-in report on each returned two matches, then one when restricted to one number. |
| [Template and CSV](Demo-template-search) | The existing Ontario training template produced a five-column CSV identical to the [practice file](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair-source.csv), including Ari’s empty city. A separate XML upload returned HTTP 403 on both installations. No new title appeared. Use the built-in exercise if the upload is unavailable. |
| [Print choices](Label-output) | We checked the page size, text and rendering of [four single-page PDF outputs](Developer-verify-downloads). The example general label printed `Dr. null` in the PDF. We did not test a physical printer. |

These checks supplement the earlier installation, migration and upgrade rehearsals below. The server rehearsals were not repeated for this sign-in review. The [BC remittance discrepancy](Demo-bc-remittance) remains open. A published package, external services and site-specific settings require separate verification.

<a name="december-16-walkthrough-checks"></a>

## Installation and walkthrough checks

**Release status.** The CARLOS checkout was `6835fa59bad1d0febd437c206fd0ea4045b0a69a`. No public beta 11 tag was available at this check. The local application and DrugRef packages were `2026.08.0~beta11+wikidemo1`. The build differences below still apply.

| Question | Evidence from the disposable installations |
|---|---|
| [Which installer screens can appear?](Installer-questions) | Compared the DEB's templates and configuration with the checkout. Eight questions, four conditional notices and four alternate menu selections are pictured. Conditional notices are labelled replays. |
| [Did the import run?](Demo-migration-check) | Ontario, demonstration data off. The first fictional source stopped. A second fixture used local accounts. Source and receiver assessments, preview, automatic backup, actual import, verification, service check and the initial administrator session completed. Four patients, two appointments, 1,169 table checks, two original PDFs compared byte for byte, one absent source document and one orphan file. The settings review did not switch on external services. |
| [Can we distinguish upgrade stops?](Demo-upgrade-stop) | A deliberately incomplete simulation returned 100. On the same isolated BC receiver a controlled pause after unpacking showed iU. After configuration, the package check passed and all three counts and six PDF digests agreed. This was a planned pause before configuration, with no forced crash or interrupted DDL. |
| [Did the restored application work?](Restore-rehearsal#open-the-restored-chart-on-the-receiving-server) | Separate matching-version exercise using a BC backup, another host, local deployment settings and no network cutover. An early service check failed and the repeat passed. We corrected document ownership in the isolated copy. The file served from the chart then matched the original 47,212 bytes by SHA-256. |
| [Do edits survive reopening?](Guided-demos) | Observed Cut recovery, one change in a three-date series, separate chart windows, provider-specific Inbox state, a consultation attachment and a local pharmacy preview. Compared two filed letter templates, two form libraries, a real PDF download and a second annotation save. Both earlier PDFs kept their hashes. |
| [What differed between reports?](Developer-report-export) | Desk pair returned two rows in the source, no result after the XML alone moved. The selected-provider dashboard opened three detail rows and exported the matching CSV. The Ontario example distinguished a repeat from a −5.00 adjustment. The BC example reproduced the [missing second line](BC-billing-reports#which-return-did-the-invoice-link-open). |
| [Which staff screens were checked?](Clinic-administration) | Compared two active tickler recipients and a control, separate clinic filters, a retained inactive assignee, provider reassignment counts, a login report and an immediate Clinic Message expiry. These were separate exercises. |

**Scope of the browser evidence.** Selected Playwright scenarios and extra capture steps used synthetic records. These results cover the named observations only. A clinic-default dashboard window, a later multisite window, a separate pharmacy preview route and a generic print scenario did not complete in the broader runs. A later pharmacy history step closed its page. Successful narrower comparisons are described on the relevant pages. The retired System Messages checks skipped. The current **Clinic Messages** editor was exercised directly. No external transmission or payer acceptance is implied.

**Documentation check.** See the [illustrated index](Screenshot-capture-queue) and [screenshot inventory](Developer-guide-screenshots#find-every-guide-using-a-screenshot) for the current coverage. The [original thirteen routes](Wiki-design-review#include-readers-setting-up-a-server) and [twelve additional routes](Wiki-design-review#check-the-sign-in-routes) cover common starting points from Home. Reader timings and final release verification remain separate checks.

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

## Upgrade rehearsal

A separate, network-isolated Ubuntu 26.04 amd64 systemd container started with the published **2026.08.0-beta10** CARLOS and DrugRef packages, `carlos-ctl` 1.3.7 and Ubuntu's 3.0.14 ModSecurity pair. The three downloaded application packages were checked against their release checksums. The destination was the locally built beta11 set described above, including `carlos-ctl` 1.5.2 and both CARLOS 3.0.17 backports.

| Stage | Observed result |
| --- | --- |
| Before the change | Ontario demonstration database. Full backup, scratch restoration and status checks passed. Saved patient, appointment and provider counts and the SHA-256 digests of six PDFs. |
| Package transaction | Simulation proposed five upgrades and no additions or removals. Apt installed the five local packages together with `--no-remove` and preselected answers. |
| Before browser activity | Package audit was clean. MariaDB, nginx, CARLOS and the PDF renderer were active. The service check passed. The last successful migration displayed changed from `1.0.59.62` to `1.0.59.83`. |
| Data comparison | The counts remained **3,000 patients, 11 appointments and 24 providers**. All six PDF digests matched. These comparisons do not establish row-by-row equivalence. |
| After upgrade | First-login reset succeeded. Packaged Chromium ran `application-health`, `appointment-lifecycle`, `drug-search`, `echart` and `tickler-crud`. **Five passed, zero failed, zero skipped.** These results are separate from the fresh-install selection. |

The [download check](Download-and-verify-packages) accepted the three previous-release files and five local build files with matching checksums. Separate negative tests stopped on a missing checksum and a mismatched checksum. Local hashes test the checking procedure only. Published beta11 downloads and attestations still require verification when available.

## How the illustrations were made

Playwright captured the working application using synthetic data. Separate exercises included registering a fictional patient, booking a visit and finding it in appointment history, creating a tickler and uploading a fictional visit summary. An annotated PDF was saved and reopened. The source file's SHA-256 digest stayed unchanged and the saved copy contained the additional text.

For the [installer walkthrough](Installer-questions), a separate Ubuntu 26.04 environment ran `dpkg-preconfigure` with the candidate package and the dialog frontend. The email question belongs to the ACME branch. The illustrated prompts and real command output were captured in a terminal and rendered with xterm.js and Chromium. The actual package installations used preselected answers. The screenshots do not establish certificate issuance or a successful public deployment.

### More illustrated examples on Ontario and BC installations

We used Playwright with two isolated Ubuntu 26.04 installations of the same local beta11 build. The clinic names, patients, entries and amounts in these examples are fictional.

| Area | What we saw in the application |
| --- | --- |
| [Schedule](Repeat-appointments) | A search for three openings supplied start times to the booking editor. A weekly repeat of a 15 December appointment added 22 and 29 December and 5 January to Appointment History. |
| [Contacts](Contacts-and-care-team) | Reopened a Master Record after an extension change, viewed phone and address history and checked a linked contact in the eChart team window. |
| [Notes](Chart-corrections) | Signed a practice note, edited it, signed again and opened the revision number. Both versions appeared in Note Revision History. The [Print Notes](Patient-record-requests) images document the selector, date fields and section icons. They don’t validate a complete chart export. |
| [Measurements](Measurement-history) | A sample value appeared in the open editor, the previous-value row and the history table. The Vitals group in Administration listed the same five types as the input window. |
| [Messenger](Messenger-and-patient-links) | Sent a linked message to the same demo account. Opened the Inbox item, the chart list and the reply editor. |
| [Templates](Report-by-template) | Ran a local roster template. The 24 demo rows narrowed to one when filtered by provider type. |
| [BC billing](BC-payments) | The BC schema was installed separately. First login and `carlos-ctl check` passed. We loaded a fictional private invoice of 23.00 as test data and recorded a cash payment of 5.00 in the browser. Both the invoice and list showed 18.00 owing. This checks the local payment display and arithmetic, without testing invoice creation, MSP codes, remittance handling or Teleplan delivery. |

We also opened configuration and lookup screens for the illustrated guides. Screens showing controls alone do not establish that an external lookup, merge, upload, transmission, print or administrative change completed.

## Training examples and limits

We used the same beta11 candidate in separate Ontario and BC demonstration installations on Ubuntu 26.04. The containers had no external network. Every patient, message and payment in these examples is fictional. Some test names start with `FAKE-PW` and a string of letters and numbers. The long suffix lets the test find its own entries.

Playwright opened the real screens in packaged Chromium. Some pictures focus on a menu, a row or a section of a longer window. Label, envelope and eForm output examples show pages rendered from the files CARLOS generated. The [practice PDF](Import-a-blank-PDF) and [two report definitions](Create-a-report-template) are the same inputs used for the examples.

| Walkthrough | What we checked |
| --- | --- |
| [Schedules](Build-a-provider-schedule) | Created two provider templates. On a provider without existing hours we applied the morning grid to Tuesday and Wednesday, then changed Tuesday alone. The day sheets showed four codes starting at 14:00 and 09:00 respectively. The calendar can open on the current month even for a later effective period. |
| [Templates](Encounter-templates) and [pharmacies](Preferred-pharmacies) | Saved Office copy, found it with Quick Open and inserted its text. Created and edited a directory branch, linked it to a test chart, removed the preference and checked the directory separately. Verified that a preview can suppress pharmacy details and that a reprint can include them again. |
| [Tickler](Tickler-bulk-actions) and [Messenger](Messenger-attachments) | Checked selection on a paged list, completion, reactivation and the deleted filter. Created a contact group and selected it in the editor. Sent a linked message to the same training account and saw two separate downloads on the received message. |
| [Documents](Combine-and-refile-documents) | Checked an edited description, combined PDF page count, an identical copy in the default queue and a replacement PDF with a different page count. Checked a clinic description button in Fast mode. |
| [Inbox](Inbox-item-status) | Two separate provider reviews retained their own state. Checked forwarding, filing and multiple versions. The same date filter counted three documents and one lab in service/observation mode and one document and two labs in received/created mode. |
| [Reports](Create-a-report-template) | Checked a one-row patient set in the export selector. A 21-character name was stored as 20 characters. Ran both XML examples and compared the first result with the downloaded CSV and XLSX. |
| [Ontario payments](Ontario-private-payments) | Three payments on a fictional 73.89 invoice left 65.25, 53.23 and 0.00. Compared item allocations, history, balances and invoice output. Imported a synthetic remittance and a claims error file. Verified a paid item and a rejected item separately. No file went to a payer. |
| [eForms](eForm-package) | Imported the two-page PDF, reviewed the proposed fields and saved a template. Exported the ZIP on Ontario and imported it on BC. Both backgrounds loaded and the saved extension reopened as 202 on BC. Also checked radio groups, independent boxes, an image and a drawn test mark after save, reopen and clear. |
| [Measurement settings](Custom-measurement-types) | Created a type and group and checked the chart menu. Separate automated checks covered type, group and mapping changes. The [graph example](Measurement-plots) used three preloaded rows with known values, dates and a different order of entry. |

### Exceptions to keep in mind

- **PDF import and printing.** Text recognition was unavailable in this offline example. Embedded PDF controls were detected. The importer also proposed unwanted fields. Both systems printed the end of the footer on a third page for the two-page example. The pictures show that result. Physical printers and label stock were not tested.
- **Messenger.** The automated attachment check stopped on `net::ERR_ABORTED` while returning from Attach, including a retry without screenshots. Download of a pre-existing PDF, transferred items and Preview had already passed. A separate browser walkthrough reached the received message and both download buttons. The full automated check remains unresolved.
- **eForm groups.** A scripted selection check failed twice. In a separate browser walkthrough we created Office forms, selected it, added two templates and saw the different counts in Add eForm and Current eForms. [The selected group matched in a later check after waiting for the panel](eForm-groups#did-the-group-selection-finish). The original timing issue remains open.
- **Measurements.** One entry attempt for the new counter returned an unconfirmed save. No row was present when we checked. We loaded three fictional observations directly to check the table and native graph separately. The automated graph test required Tesseract, which was absent. We compared the dates and points visually. This does not validate saving that custom entry.
- **Scope.** These are selected application checks and walkthroughs. Some automation captured only the steps relevant to the guides. They do not constitute a complete test suite or a release sign-off. Screens can differ with the role, province, clinic settings and available integrations.

## Walkthrough checks on the Ontario training copy

We reopened the Ubuntu 26.04 installation of the same beta11 candidate with external networking off. Playwright used the application through local HTTPS. The examples below use invented patients, account names and documents. Dates and generated numbers belong to that copy.

| Example | What we verified |
| --- | --- |
| [Register from an appointment](Patient-registration#start-from-an-empty-appointment) | **Add Record** returned Ari to the same provider, date and 11:30 start time. Closing before **Add Appointment** left a searchable record with an empty appointment history. |
| [Move and cancel](Appointments-and-schedules#move-the-same-booking) | Jo’s 10:00 booking moved to 10:30. We checked the green **Here** row, weekly view, report and 10:30–10:59 history entry. We cancelled that booking, hid and showed its row and ran the report again. |
| [Practice exercises](Practice-clinic) | Changed one extension and read both values in history. Signed a fictional note twice and opened both versions. Created a dated tickler, narrowed the table and checked its status after completion. Changed the print selections without printing. |
| [Recover an interrupted entry](Note-locks-and-recovery#did-it-keep-the-last-few-words) | Leaving after an automatic draft save while typing recovered only the beginning of the sentence. We restored the missing ending in the training copy, clicked **Save** and saw both complete lines under **rev 1** after reopening. A draft timestamp cannot confirm the last keystroke. |
| [Letters](Letters-and-templates#where-did-my-letter-go) and [forms](Forms-and-eForms#which-copy-did-i-save) | Uploaded an edited copy of the built-in HTML starter, generated a letter for one fictional patient and opened the PDF filed in Documents. Changed its description and reopened the page. Located a separate saved eForm by subject and inspected its second page. |
| [Report selection](Reporting-and-data-quality#try-a-report-with-two-known-records) | Two demographic IDs returned two records with the three requested columns. The set name was typed to show the control. That example stops before saving the set. |
| [Transfers](Data-import-and-export) and [fax](Fax-setup-and-delivery) | Opened the controls and read the disabled or idle notices. The screenshots cover the menu, scope and recovery controls. No CDS job was submitted and no fax left the training system. |

The browser checks for draft recovery, switching notes with unsaved changes, and appointment cancellation and no-show passed. The new-patient booking check reported an aborted script request on two runs, including one without capture. A separate step-by-step walkthrough and a final standalone run of the unchanged check both reached the original booking with the new patient selected. The cause of the intermittent abort remains unconfirmed.

## Additional beta11 guide checks

The illustrated demos and practice downloads were checked on the same Ubuntu 26.04 demonstration packages and source revision listed above. The Ontario and BC containers were isolated from external services. The BC copy also ran with multiple sites enabled for the site exercises. The original setting was restored. No beta11 release tag was present at the last check.

| Example | What the check established |
| --- | --- |
| [Waiting list](Demo-opening) and [site selection](Demo-sites) | Playwright exercised the waiting-list prompt, copying and moving appointments, site filters and the saved appointment location. A separate run checked status colours and type defaults. Card reader input was simulated. |
| [Registry](Demo-registry) and [Health Tracker](Demo-tracker) | Chart rows were compared with stored statuses and report filters. Personal additions, revert, clinic visibility and a selected-item print preview were checked. These examples describe the interface only. |
| [Training forms](eForm-workshop) | Three original HTML templates were uploaded. The saved field history, latest reference, empty measurement case and populated counter were checked. A receipt opened from Documents and its PDF text matched the practice reference. |
| [Scan](Demo-scan) and [email](Demo-email) | A three-page PDF was split. Text from the resulting files identified pages 1 and 3 together and page 2 separately. A local mail receiver checked the training message and attached PDF. A refusal, resolution and uncertain delivery were tested locally. |
| [Reports](Report-cookbook) | All twelve XML files were loaded into the template library and run in CARLOS. Displayed headings and training results were checked against database output. The dashboard exercises compared exported CSV content including accented, quoted and multiline fields. |
| [HRM](Demo-HRM) and [Inbox](Demo-macro) | Local example reports were used to check description, category, routing, version choices, print, attachment retrieval and linked tasks. The lab macro check compared the comment and tickler with the saved data. |
| [Clinic settings](Clinic-settings) | Selected Ontario form, fee and location steps, BC fees and associations, provider reassignment, consultation choices, measurement mapping and dashboard menus were checked with temporary data. |
| [Workstation comparison](Workstation-checks) | The final beta11 demonstration copy was opened again in Chromium. Its sample chart, history, saved form and document rows were compared. The separate package upgrade rehearsal above has its own evidence. |

### Scope of the browser checks

These were selected Playwright workflows and individual steps. The reruns below narrow the earlier exceptions. Results apply to the named configuration and action. There was no full release regression or live delivery.


## Expanded walkthroughs and second-host checks

**Source revision `6835fa59bad`.** We checked the upstream revision again. The beta 11 tag was still absent. The following checks used the locally built Ubuntu 26.04 amd64 packages identified above and fictional data. The browsers ran against the isolated installations. Some scenarios extended CARLOS test fixtures to capture intermediate screens, compare two accounts or reopen the saved row. The results cover the selected steps.

| Area | Evidence from the additional run |
| --- | --- |
| [Booking changes](Demo-booking-history) | Ontario. Four counted rows became three and then two. History retained both earlier times with distinct labels. The first edit closed before submission kept the old reason. |
| [Draft recovery](Demo-save-check) | The author recovered the stored text after the test browser context was closed. The other provider had no copy. Saving produced one unsigned note and cleared the draft. |
| [Documents](Demo-document-folders) and [tickler](Demo-tickler-file) | Two accounts opened document 4974 from different chart layouts. The sender and assignee could reopen the tickler and its single stored attachment. The assignee’s paperclip opened the PDF. |
| [Inbox](Demo-two-inboxes) and [versions](Demo-report-versions) | After A acknowledged the report B retained it in New. Both review lines persisted. In a separate synthetic feed the correction opened as v2. The chart linked to that version, v1 retained its own review and the older Filed item was separately checked. |
| [Receipt](Demo-receipt-check) | The filed PDF and browser print sample both contained East desk, E-21 and Practice desk. Nineteen print-decision tests passed. The toolbar check passed with the Desk receipt selected explicitly. It intercepted saves and printing. |
| [Saved set](Demo-saved-set) | Two members were retained after one temporary surname change reduced the query to one row. The template export preserved both numbers and an empty CSV field. We restored the synthetic name. |
| [Ontario](Demo-ontario-return) | The loaded return showed $56.40 invoiced and $34.70 paid. We reopened invoice 25 after a local training edit. No resubmission or later response was tested. |
| [BC](Demo-bc-remittance) | The synthetic return had $54.50 billed and $23.00 paid. We checked the refusal, its linked local claim and the Billed and Summary PDF and CSV responses. |
| [Fax](Demo-fax-status) | Tested queue filters using separate synthetic rows and one inactive-line fixture at three staged states. There was no external fax connection, gateway transition or receipt. |
| [CDS](Demo-transfer-inventory) | On a disposable BC target the initial dry run stopped before writing because the baseline key was unavailable. After preparing the test key, the dry run planned four units. Execution completed four units and released maintenance. We reviewed the source-provider warning and matched the single imported PDF byte for byte. The other source file had been deliberately omitted from the handoff. |
| [BC upgrade](Upgrade-comparison) | Separate from Ontario. The first beta 10 start needed more build-host space and an application restart. After the baseline checks passed, the five-package upgrade, migrations, service checks, six PDF hashes and three row counts agreed. |
| [Restore](Restore-rehearsal) | A fresh backup and database drill ran on the BC source. Restored files and dump were transferred to another isolated Ubuntu host. The scratch database had 3,000 demographic, 11 appointment and 24 provider rows. The settings file was present and six PDF digests agreed. This did not test an application cutover, key-dependent integrations, off-site recovery or binary-log replay. |

**Looking for the latest results?** [Start with the current comparisons](#current-results-and-open-questions). The list below records the exceptions from this earlier run.

### What needs another check

- **BC sequence link.** A separate Invoice List check showed `0000101` instead of the expected `0000102`. That assertion failed. Check the actual return details.
- **eForm output.** Automatic template selection still opened a blank page. This earlier test did not capture a Download event. [A later repeat retrieved the file and found a new editable row](Demo-receipt-check#what-did-download-add). The saved PDF check and the print decision tests have narrower scopes.
- **Selected BC checks.** Consultation follow-up date changes and the audit report read checks passed. We did not test audit purging. The card preference check found a normalized phone number instead of the expected punctuation. A flowsheet print assertion, a missing configured item in another flowsheet and the group note selection check remained unresolved.
- **Other scenarios.** The Ontario dashboard opened and matched the indicator counts, but a further drilldown did not open the expected popup. Earlier multi-site tickler routing and wider billing configuration checks remain open. A pictured task elsewhere does not establish that these cases passed.
- **Release and delivery.** Recheck the published artifacts and address dataset. External services, independent delivery receipts and live payer decisions remain outside the test. The [navigation worksheet](Wiki-design-review) is for future reader trials. No timed user study was conducted.

## Documentation checks

The local checks cover internal page links and section anchors, preserved page names, topic routes, image placement and referenced paths in the pinned source trees. The Chromium preview checks content at 390 and 1,240 pixels and with enlarged content. GitHub supplies its own styles. See [how to repeat the navigation review](Wiki-design-review).

## Source review and limitations

Guidance also draws on the project’s [technical notes](https://github.com/carlos-emr/carlos/tree/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs), page templates, application actions, automated scenarios and packaging files. The [property reference](Carlos-properties-reference) was compared with the 334 distinct active keys in the bundled file. The effective values on a clinic server can differ.

- Screen captures establish appearance. Some views were opened directly. A picture of a form or empty queue provides no evidence that a send, submission or transfer succeeded.
- The review did not qualify BC billing, real payer submissions, external fax delivery, production lab and hospital feeds, national address data, or provincial and third-party services.
- Plan a separate site-specific migration or CDS rehearsal. The Ontario and BC upgrade rehearsals started at beta 10. Early alpha upgrades, a full switch to a restored host and production recovery remain untested here.
- This review cannot establish clinical suitability, regulatory compliance or release readiness. Complete the [local readiness work](Preparing-your-clinic) before clinical use.

[Build a package set](Package-build-and-validation) · [Tests and quality](Testing-and-quality) · [Report a difference](Help-and-support)
