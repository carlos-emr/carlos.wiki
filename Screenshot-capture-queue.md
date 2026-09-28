# Screenshot capture queue

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

Each **SCREENSHOT NEEDED** marker identifies a 2026.08 view to capture during the live review. Search for its code to find the place in the guide. Remove a marker only after adding the image and checking the written instructions against that screen.

The writing baseline is `release/2026.08` at `4d4f29b`. Use a running 2026.08 installation and fictional patients, staff, destinations, and results. Capture the full task state specified in the marker, with enough surrounding navigation for readers to recognize the screen. Never include passwords, tokens, real patient data, or browser tabs with sensitive information. Give the image useful alternative text, the exact build version, and a review date. If the screen differs from the guide, correct the text before inserting the image.

One marker may call for two related views. Use two clearly labelled images if a single image would make fields unreadable. Store approved images with the wiki and link them from the marked page.

## Clinic work

- **`CL-ACCESS` — [Accounts, roles, and access](Accounts-roles-and-access):** Capture the release/2026.08 Administration user and security views with fictional staff accounts. Show account status, provider association, role or privilege controls, and where changes are saved. Blur any credential fields.
- **`CL-APPOINTMENT` — [Appointments and schedules](Appointments-and-schedules):** Capture the release/2026.08 appointment editor opened from a fictional patient's schedule row. Show the selected provider, date, start time, appointment type, and save control; use no real names or contact details.
- **`CL-BILLING` — [Billing and payments](Billing-and-payments):** Capture the release/2026.08 billing screen for a fictional encounter, including province-specific claim fields, service code, diagnostic code, submission status, and a separate rejection or remittance view. Do not use real identifiers.
- **`CL-CORRECTION` — [Correct a chart entry](Chart-corrections):** Capture a fictional release/2026.08 draft note and the correction option available for a finalized note. Show status and history if available; if the role cannot amend the note, capture that limit and update the guide.
- **`CL-CONFIG` — [Clinic configuration](Clinic-configuration):** Capture the release/2026.08 Administration navigation and one shared setting, such as appointment types or document categories. Show how the corresponding staff screen reflects that setting using fictional data.
- **`CL-DOCUMENTS` — [Documents and faxes](Documents-and-faxes):** Capture the release/2026.08 document Inbox or upload view with a fictional unmatched item and a matched item. Capture the fax status view showing sent and failed states with synthetic destinations.
- **`CL-COVER` — [Follow-up and team coverage](Follow-up-and-team-coverage):** Capture release/2026.08 fictional Inbox and tickler views that show assignee, date, read or acknowledged state, and an unresolved task. Highlight where the team can confirm completion.
- **`CL-TEMPLATE` — [Maintain forms and templates](Form-template-management):** Capture the release/2026.08 eForm administration list and edit or import screen, with a fictional template and version name. Pair it with the resulting form opened from a fictional chart.
- **`CL-EFORM` — [Forms and eForms](Forms-and-eForms):** Capture a release/2026.08 eForm for a fictional patient before saving, and the saved form's print/PDF view. Show the form name, patient context, save control, and output preview without personal data.
- **`CL-LAB` — [Laboratory results and reports](Laboratory-results-and-reports):** Capture a fictional result opened from the release/2026.08 Inbox. Show patient and provider identifiers, received date, result version if present, acknowledgment control, and follow-up or tickler action. Use synthetic values.
- **`CL-RX` — [Medications, prescriptions, and allergies](Medications-and-allergies):** Capture the release/2026.08 prescribing screen for a fictional patient, showing the medication search, dose fields, pharmacy, alerts area, and save/delivery controls. Use a harmless fictional prescription example approved by a clinician.
- **`CL-TASKS` — [Messages, tasks, and reminders](Messages-and-ticklers):** Capture the release/2026.08 messenger compose view and tickler entry view with fictional content. Show patient context, recipient or assignee, due date, and the list where completion can be checked.
- **`CL-CHART` — [Patient charts and encounter notes](Patient-chart-and-encounters):** Capture the release/2026.08 eChart for a fictional patient, with chart header, CPP, note editor, and save/sign controls identified. Do not expose seeded credentials or real chart data.
- **`CL-CONTACT` — [Record patient contact and follow-up](Patient-contact-and-follow-up):** Capture a fictional release/2026.08 patient message or tickler from its normal chart entry point, with assignee, due date, and completion status visible. Use a neutral appointment-related request.
- **`CL-RECORD-REQUEST` — [Requests for patient records](Patient-record-requests):** Capture the release/2026.08 chart print or export choices for a fictional patient, plus a preview showing how included sections can be checked. Do not capture a complete identifiable chart.
- **`CL-REGISTRATION` — [Patient registration and demographics](Patient-registration):** Capture the release/2026.08 demographic edit view with fictional values. Highlight patient identifiers, contact fields, provider assignment, and the save action. Include enough surrounding navigation to show how the screen was reached.
- **`CL-VISIT` — [Follow a patient visit](Patient-visit-walkthrough):** Capture a fictional patient's release/2026.08 schedule row and the chart entry reached from it. Show only the navigation and record context; use separate crops if one image would make labels unreadable.
- **`CL-LAUNCH` — [Prepare your clinic for CARLOS](Preparing-your-clinic):** Capture a fictional release/2026.08 Administration overview and a configured schedule. Show the route to user access, appointment settings, forms, and reports. Do not expose live clinic settings.
- **`CL-PREVENTION` — [Preventive care and measurements](Preventive-care-and-measurements):** Capture two fictional release/2026.08 views: a measurement entry with units and a saved trend, and a prevention entry with its history. Show only features available in the chosen clinic configuration.
- **`CL-AUDIT` — [Privacy and audit](Privacy-and-audit):** Capture the release/2026.08 security or audit report with synthetic user and patient identifiers. Show its filters and event columns, while hiding IP addresses and any real account information.
- **`CL-REFERRAL` — [Referrals and consultations](Referrals-and-consultations):** Capture the release/2026.08 consultation request for a fictional patient, showing recipient, reason, attachments, and send or print choices. A second capture should show where outstanding requests are reviewed.
- **`CL-REPORT` — [Reporting and data quality](Reporting-and-data-quality):** Capture the release/2026.08 report index, a fictional report's parameters, and its output. Show the date range and provider selection. Use a small synthetic dataset with no real patient rows.
- **`CL-SIGNIN` — [Signing in and finding your way](Signing-in-and-navigation):** Capture the signed-in schedule and top navigation in release/2026.08. Use fictional patient names. Label the route to patient search, Inbox, and sign-out; hide browser account details.
- **`CL-FIRST-DAY` — [Your first day](Your-first-day):** Capture the release/2026.08 landing view with the schedule date, provider selector, and routes to Inbox and patient search visible. All patient and staff details must be fictional.

## Running CARLOS

- **`OP-COMMANDS` — [Server administration commands](Administration-command-reference):** Capture a synthetic terminal showing `carlos-ctl --help` and a redacted successful `carlos-ctl check`. Keep the command and result in the same frame.
- **`OP-BACKUP` — [Backups and recovery](Backups-and-recovery):** Capture synthetic `carlos-ctl backup status` output showing a recent backup and verification. Do not show repository credentials, patient filenames, or remote storage addresses.
- **`OP-TRANSFER` — [Data import and export](Data-import-and-export):** Capture a synthetic source-to-target reconciliation sheet and the release/2026.08 destination chart showing a matching patient, encounter, and document. Use only fictional records.
- **`OP-INSTALL` — [Installation and deployment](Installation-and-deployment):** Capture a synthetic release/2026.08 installer dialog for hostname and certificate choice, followed by successful `carlos-ctl check` output. Do not show passwords, real DNS names, or certificate keys.
- **`OP-INTEGRATIONS` — [Integrations and services](Integrations-and-services):** Capture fictional release/2026.08 fax provider settings and a synthetic delivery status. For a lab feed, capture a synthetic result in the destination Inbox. Hide tokens, endpoints, and real patient identifiers.
- **`OP-TROUBLESHOOT` — [Monitoring and troubleshooting](Monitoring-and-troubleshooting):** Capture synthetic failed `carlos-ctl check` output and the relevant journal or WAF result. Show the same timestamp across the two views; redact addresses and record content.
- **`OP-CAPACITY` — [Performance and capacity](Performance-and-capacity):** Capture a synthetic slow request's timestamp beside server memory, disk, and application log summaries. Show the measurement period and units, not just a single unlabelled number.
- **`OP-MAINTENANCE` — [Routine server maintenance](Routine-maintenance):** Capture a synthetic terminal with `carlos-ctl check`, `backup status`, and `cert status` summaries. Crop out keys, hostnames, and patient details.
- **`OP-SERVER-BASICS` — [Server basics](Server-basics):** Capture a terminal on a synthetic release/2026.08 installation showing the command prompt, `hostname`, and a successful `sudo carlos-ctl check`. Hide addresses, tokens, and patient data.
- **`OP-CONFIG` — [Server configuration reference](Server-configuration-reference):** Capture a synthetic terminal with the names of these files and the relevant `carlos-ctl` apply command. Redact values; the image should teach which file controls which service.
- **`OP-SECURITY` — [Server security](Server-security):** Capture synthetic `carlos-ctl cert status` and `waf status` output, plus browser certificate details for the site name. Do not include private keys or real administrative users.
- **`OP-UPGRADE` — [Upgrades and migration](Upgrades-and-migration):** Capture synthetic before and after About-page build identity plus the final `carlos-ctl check`. Keep the exact version visible and credentials hidden.

## Development

- **`DEV-API` — [APIs and interfaces](APIs-and-interfaces):** Capture a release/2026.08 API client request against fictional data, showing authentication method without the secret, response status, and a matching application record. Include the exact endpoint version.
- **`DEV-ARCH` — [Architecture and codebase](Architecture-and-codebase):** Capture an editor showing one release/2026.08 request's web entry point, Java handler, and matching test in a compact file tree. Use an appointment or demographic example and label the links between files.
- **`DEV-AUTH` — [Authentication and permissions in the code](Authentication-and-permissions):** Capture a fictional release/2026.08 role configuration and the corresponding allowed and denied application outcomes. Show no passwords, session cookies, or tokens.
- **`DEV-DB` — [Database and migrations](Database-and-migrations):** Capture an editor view of the release/2026.08 migration directories and one short migration header, with a synthetic `db-info` result. Show common and province-specific paths without database credentials.
- **`DEV-SETUP` — [Development environment](Development-environment):** Capture the editor's container status, running services, and CARLOS sign-in page for a release/2026.08 local environment. Hide credentials and any host-specific paths.
- **`DEV-RELEASE` — [Releases and maintenance](Release-and-maintenance-process):** Capture a fictional GitHub release page showing exact version, assets, checksums, and provenance labels. Include the matching About-page build identity; do not imply this capture is a publication approval.
- **`DEV-TESTS` — [Testing and quality](Testing-and-quality):** Capture a focused test result and a browser check's fictional patient view for release/2026.08. Show the command, test name, and pass/fail summary without secrets.
- **`DEV-FIRST-CHANGE` — [Make your first code change](Your-first-code-change):** Capture a compact editor diff, the related test, and a fictional before/after application screen. Each frame should show the same behavior, with no real data.

## Shared help

- **`SH-PROBLEMS` — [Help with common problems](Common-problems):** Capture fictional release/2026.08 examples of a missing-permission menu, a pending fax, and a failed eForm PDF. Show the visible status and where the reader checks it; no real patient data.
- **`SH-DOWNTIME` — [When CARLOS is unavailable](Downtime-and-return-to-service):** Capture a synthetic release/2026.08 return-to-service check: successful sign-in, a fictional chart, a saved form or PDF, and a resolved follow-up item. Do not photograph real downtime records.
- **`SH-RELEASE` — [Release notes](Release-notes):** Capture the release/2026.08 About page showing exact build identity and a matching GitHub release page showing the same version and asset list. Hide signed-in staff details.
- **`SH-QUICK` — [Quick reference for clinic work](Training-and-quick-reference):** Capture a compact fictional release/2026.08 schedule, chart header, Inbox, and tickler list as four small labelled images. Each must leave enough context to recognize the screen.

[Writing guide and page templates](Writing-guide) · [Wiki design review](Wiki-design-review)
