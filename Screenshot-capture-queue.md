# Screenshot capture queue

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

Each **SCREENSHOT NEEDED** marker sits beside the part of a guide that the image should explain. Search for its code to find the exact place. Capture each requested view separately so the labels remain legible; a few related images can appear together in the finished guide. Replace a marker only after checking that the written explanation matches the live screen.

The writing baseline is `release/2026.08` at `4d4f29b`. Use a running 2026.08 installation and fictional patients, staff, destinations, and results. Capture enough surrounding navigation for readers to recognize the screen. Never include passwords, tokens, real patient data, or browser tabs with sensitive information. Give each image useful alternative text, the exact build version, and a review date. If the screen differs from the guide, correct the text before inserting the image.

Store approved images with the wiki and link them from the marked page. The code in this list is a capture identifier, not text for a published caption.

## Clinic work

- **`CL-ACCESS` — [Accounts, roles, and access](Accounts-roles-and-access):** Capture the release/2026.08 Administration user and security views with fictional staff accounts. Show account status, provider association, role or privilege controls, and where changes are saved. Blur any credential fields.
- **`CL-APPOINTMENT-EDITOR` — [Appointments and schedules](Appointments-and-schedules):** Capture the release/2026.08 appointment editor opened from a fictional patient's schedule row. Show the selected provider, date, start time, appointment type, and save control; use no real names or contact details.
- **`CL-APPOINTMENT-RESULT` — [Appointments and schedules](Appointments-and-schedules):** Show the saved fictional appointment in the intended schedule, with its status visible; include a changed or cancelled booking if that status is shown separately.
- **`CL-APPOINTMENT-SCHEDULE` — [Appointments and schedules](Appointments-and-schedules):** Show a fictional schedule with its date, provider, location, and an available slot clearly visible. Highlight where an existing appointment is opened.
- **`CL-AUDIT` — [Privacy and audit](Privacy-and-audit):** Capture the release/2026.08 security or audit report with synthetic user and patient identifiers. Show its filters and event columns, while hiding IP addresses and any real account information.
- **`CL-BILLING-CLAIM` — [Billing and payments](Billing-and-payments):** Show a fictional encounter’s billing form with patient context, service date, provider, service and diagnostic codes, and the save or submit control. Use the province configured for the capture site.
- **`CL-BILLING-REMITTANCE` — [Billing and payments](Billing-and-payments):** Show a separate fictional rejection or remittance entry and the control used to reconcile or correct it.
- **`CL-BILLING-STATUS` — [Billing and payments](Billing-and-payments):** Show the fictional claim or batch after submission, with its status and identifier visible.
- **`CL-CHART` — [Patient charts and encounter notes](Patient-chart-and-encounters):** Capture the release/2026.08 eChart for a fictional patient, with chart header, CPP, note editor, and save/sign controls identified. Do not expose seeded credentials or real chart data.
- **`CL-CONFIG-ADMIN` — [Clinic configuration](Clinic-configuration):** Show Administration navigation and one shared setting, such as appointment types or document categories, before the change is saved.
- **`CL-CONFIG-STAFF` — [Clinic configuration](Clinic-configuration):** Show the same setting reflected in the corresponding fictional staff workflow after saving.
- **`CL-CONTACT` — [Record patient contact and follow-up](Patient-contact-and-follow-up):** Show a fictional tickler linked to a patient contact, with its chart entry point, assignee, due date, and completion state visible. Use a neutral appointment-related request.
- **`CL-CORRECTION` — [Correct a chart entry](Chart-corrections):** Capture a fictional release/2026.08 draft note and the correction option available for a finalized note. Show status and history if available; if the role cannot amend the note, capture that limit and update the guide.
- **`CL-COVER-INBOX` — [Follow-up and team coverage](Follow-up-and-team-coverage):** Show a fictional Inbox available to a covering account, with the provider or assignment context, item date, and read or acknowledged state visible.
- **`CL-COVER-TICKLER` — [Follow-up and team coverage](Follow-up-and-team-coverage):** Show a fictional tickler list available to the same covering account, with assignee, due date, an open item, and its completion state or control visible.
- **`CL-DOCUMENTS-FAX` — [Documents and faxes](Documents-and-faxes):** Show a fictional outgoing fax preview or destination check, then the **Manage Faxes** status view from an account with fax-status permission. Include sent and failed examples with synthetic destinations.
- **`CL-DOCUMENTS-INBOX` — [Documents and faxes](Documents-and-faxes):** Show the fictional document Inbox or upload view with one unmatched item and one matched item; make the patient-matching and assignment controls visible.
- **`CL-EFORM-EDITOR` — [Forms and eForms](Forms-and-eForms):** Show a fictional patient’s eForm before saving, including the form title, patient context, prefilled fields, and save control.
- **`CL-EFORM-OUTPUT` — [Forms and eForms](Forms-and-eForms):** Show the saved fictional form and its print or PDF preview, with page breaks and any signature area visible.
- **`CL-FIRST-DAY` — [Your first day](Your-first-day):** Capture the release/2026.08 landing view with the schedule date, provider selector, and routes to Inbox and patient search visible. All patient and staff details must be fictional.
- **`CL-LAB-FOLLOWUP` — [Laboratory results and reports](Laboratory-results-and-reports):** Show a fictional tickler associated with a result, with its assignee, due date, and open state visible.
- **`CL-LAB-INBOX` — [Laboratory results and reports](Laboratory-results-and-reports):** Show a fictional incoming result in the Inbox with patient, provider, received date, and its unread or outstanding state.
- **`CL-LAB-REPORT` — [Laboratory results and reports](Laboratory-results-and-reports):** Show the opened fictional report, including its patient context, report date, version if available, and the review or acknowledgment control.
- **`CL-LAUNCH` — [Prepare your clinic for CARLOS](Preparing-your-clinic):** Capture a fictional release/2026.08 Administration overview and a configured schedule. Show the route to user access, appointment settings, forms, and reports. Do not expose live clinic settings.
- **`CL-PREVENTION-HISTORY` — [Preventive care and measurements](Preventive-care-and-measurements):** Show a fictional prevention or immunization entry and its saved history, using only features enabled for the capture clinic.
- **`CL-PREVENTION-MEASUREMENT` — [Preventive care and measurements](Preventive-care-and-measurements):** Show a fictional measurement entry with date and units, followed by its saved trend view.
- **`CL-RECORD-REQUEST-OPTIONS` — [Requests for patient records](Patient-record-requests):** Show the eChart **Print Notes** dialog for a fictional patient. Include selected/all/date-range note choices, the from/to dates, and the CPP, Rx, labs, preventions, and allergies print icons.
- **`CL-RECORD-REQUEST-PREVIEW` — [Requests for patient records](Patient-record-requests):** Show the opened fictional eChart PDF with the patient header and enough section headings to check the **Print Notes** selection. Do not show a complete identifiable chart.
- **`CL-REFERRAL-REPORT` — [Referrals and consultations](Referrals-and-consultations):** Show a fictional incoming consultation report linked to the patient chart and the clinician’s review state.
- **`CL-REFERRAL-REQUEST` — [Referrals and consultations](Referrals-and-consultations):** Show a fictional consultation request with recipient, reason, attachments, and send or print controls. Make the patient context visible.
- **`CL-REFERRAL-TRACKING` — [Referrals and consultations](Referrals-and-consultations):** Show where staff review a fictional sent referral and its outstanding booking or response task, including owner and status.
- **`CL-REGISTRATION` — [Patient registration and demographics](Patient-registration):** Capture the release/2026.08 demographic edit view with fictional values. Highlight patient identifiers, contact fields, provider assignment, and the save action. Include enough surrounding navigation to show how the screen was reached.
- **`CL-REPORT-OUTPUT` — [Reporting and data quality](Reporting-and-data-quality):** Show that report’s output from a small synthetic dataset, with the title, filters, and totals readable. No real patient rows.
- **`CL-REPORT-PARAMETERS` — [Reporting and data quality](Reporting-and-data-quality):** Show the report index and one fictional report’s parameters, including date range and provider selection.
- **`CL-RX-EDITOR` — [Medications, prescriptions, and allergies](Medications-and-allergies):** Show the prescription editor for a fictional patient, with the drug search, dose and directions, pharmacy, alerts, and save control readable. Use a clinician-approved harmless example.
- **`CL-RX-RECORD` — [Medications, prescriptions, and allergies](Medications-and-allergies):** Show a fictional patient’s current medication and allergy record, including how an uncertain or recorded reaction appears. Avoid a real prescription.
- **`CL-RX-STATUS` — [Medications, prescriptions, and allergies](Medications-and-allergies):** Show the saved fictional prescription in the chart and the queued-fax indication in the prescribing view. Use a separate **Manage Faxes** crop from an authorized account if showing eventual delivery status.
- **`CL-SIGNIN` — [Signing in and finding your way](Signing-in-and-navigation):** Capture the signed-in schedule and top navigation in release/2026.08. Use fictional patient names. Label the route to patient search, Inbox, and sign-out; hide browser account details.
- **`CL-TASKS-MESSAGE` — [Messages, tasks, and reminders](Messages-and-ticklers):** Show a fictional message in the compose view, with patient context and recipient visible.
- **`CL-TASKS-TICKLER` — [Messages, tasks, and reminders](Messages-and-ticklers):** Show a fictional tickler entry and its saved list state, with assignee, due date, and completion control visible.
- **`CL-TEMPLATE-LIBRARY` — [Maintain forms and templates](Form-template-management):** Show the eForm administration list and edit or import view with a fictional template and version name.
- **`CL-TEMPLATE-RESULT` — [Maintain forms and templates](Form-template-management):** Show that same fictional template opened from a patient chart and its saved output, so the effect of the change is clear.
- **`CL-VISIT-ARRIVAL` — [Follow a patient visit](Patient-visit-walkthrough):** Show that fictional appointment after the patient’s arrival is recorded, including the schedule status that tells colleagues the patient is ready.
- **`CL-VISIT-CHART` — [Follow a patient visit](Patient-visit-walkthrough):** Show the fictional patient’s chart header and current encounter after opening it from the appointment. Make the patient context and note state readable.
- **`CL-VISIT-FOLLOWUP` — [Follow a patient visit](Patient-visit-walkthrough):** Show a fictional task linked to the visit in its work list, including its assignee, due date, and open state.
- **`CL-VISIT-SCHEDULE` — [Follow a patient visit](Patient-visit-walkthrough):** Show a fictional patient’s booked appointment on the correct provider and date, with the route into the chart visible.

## Running CARLOS

- **`OP-BACKUP` — [Backups and recovery](Backups-and-recovery):** Capture synthetic `carlos-ctl backup status` output showing a recent backup and verification. Do not show repository credentials, patient filenames, or remote storage addresses.
- **`OP-CAPACITY` — [Performance and capacity](Performance-and-capacity):** Capture a synthetic slow request's timestamp beside server memory, disk, and application log summaries. Show the measurement period and units, not just a single unlabelled number.
- **`OP-COMMANDS` — [Server administration commands](Administration-command-reference):** Capture a synthetic terminal showing `carlos-ctl --help` and a redacted successful `carlos-ctl check`. Keep the command and result in the same frame.
- **`OP-CONFIG` — [Server configuration reference](Server-configuration-reference):** Capture a synthetic terminal with the names of these files and the relevant `carlos-ctl` apply command. Redact values; the image should teach which file controls which service.
- **`OP-INSTALL-CHECK` — [Install CARLOS on an Ubuntu server](Installation-and-deployment):** Show a redacted successful `sudo carlos-ctl check`, active eForm render-browser service, and the matching fictional site's HTTPS sign-in page. Use separate crops if the text would be unreadable in one image.
- **`OP-INSTALL-FIRST-LOGIN` — [Install CARLOS on an Ubuntu server](Installation-and-deployment):** Show the fictional site's first sign-in and forced password-reset screen as separate images. Keep all password and PIN fields empty, hide the generated credentials, and make the account context and page titles readable.
- **`OP-INSTALL-PREFLIGHT` — [Install CARLOS on an Ubuntu server](Installation-and-deployment):** Show a synthetic Ubuntu terminal with `cat /etc/os-release`, `dpkg --print-architecture`, `free -h`, and `df -h /var` plus their output. Keep the checks readable; hide the real host name and network details.
- **`OP-INSTALL-PROMPTS` — [Install CARLOS on an Ubuntu server](Installation-and-deployment):** Capture two labelled synthetic installer dialogs: the billing-province choice, where the database consequence matters, and the TLS-mode choice. Do not show credentials or real site names.
- **`OP-INTEGRATIONS-FAX` — [Integrations and services](Integrations-and-services):** Show fictional fax provider settings with credentials and endpoints hidden, plus a synthetic delivery status.
- **`OP-INTEGRATIONS-LAB` — [Integrations and services](Integrations-and-services):** Show a synthetic lab result in the destination Inbox with its patient match and route to clinical review visible.
- **`OP-MAINTENANCE` — [Routine server maintenance](Routine-maintenance):** Capture a synthetic terminal with `carlos-ctl check`, `backup status`, and `cert status` summaries. Crop out keys, hostnames, and patient details.
- **`OP-SECURITY` — [Server security](Server-security):** Capture synthetic `carlos-ctl cert status` and `waf status` output, plus browser certificate details for the site name. Do not include private keys or real administrative users.
- **`OP-SERVER-BASICS` — [Server basics](Server-basics):** Capture a terminal on a synthetic release/2026.08 installation showing the command prompt, `hostname`, and a successful `sudo carlos-ctl check`. Hide addresses, tokens, and patient data.
- **`OP-TRANSFER` — [Data import and export](Data-import-and-export):** Capture a synthetic source-to-target reconciliation sheet and the release/2026.08 destination chart showing a matching patient, encounter, and document. Use only fictional records.
- **`OP-TROUBLESHOOT` — [Monitoring and troubleshooting](Monitoring-and-troubleshooting):** Capture synthetic failed `carlos-ctl check` output and the relevant journal or WAF result. Show the same timestamp across the two views; redact addresses and record content.
- **`OP-UPGRADE-CHECK` — [Upgrades and migration](Upgrades-and-migration):** Show a redacted final `carlos-ctl check` result for the upgraded synthetic site.
- **`OP-UPGRADE-VERSIONS` — [Upgrades and migration](Upgrades-and-migration):** Show the exact build identity on the fictional site’s About page before and after the upgrade as two labelled images. Hide staff details.

## Development

- **`DEV-API` — [APIs and interfaces](APIs-and-interfaces):** Capture a release/2026.08 API client request against fictional data, showing authentication method without the secret, response status, and a matching application record. Include the exact endpoint version.
- **`DEV-ARCH` — [Architecture and codebase](Architecture-and-codebase):** Capture an editor showing one release/2026.08 request's web entry point, Java handler, and matching test in a compact file tree. Use an appointment or demographic example and label the links between files.
- **`DEV-AUTH` — [Authentication and permissions in the code](Authentication-and-permissions):** Capture a fictional release/2026.08 role configuration and the corresponding allowed and denied application outcomes. Show no passwords, session cookies, or tokens.
- **`DEV-DB` — [Database and migrations](Database-and-migrations):** Capture an editor view of the release/2026.08 migration directories and one short migration header, with a synthetic `db-info` result. Show common and province-specific paths without database credentials.
- **`DEV-FIRST-CHANGE-CODE` — [Make your first code change](Your-first-code-change):** Show a compact editor diff and the focused test for one fictional clinic behavior. The changed lines and test name should be readable.
- **`DEV-FIRST-CHANGE-UI` — [Make your first code change](Your-first-code-change):** Show the same behavior in the application before and after the change, using a fictional patient or appointment.
- **`DEV-RELEASE` — [Releases and maintenance](Release-and-maintenance-process):** Capture a fictional GitHub release page showing exact version, assets, checksums, and provenance labels. Include the matching About-page build identity; do not imply this capture is a publication approval.
- **`DEV-SETUP` — [Development environment](Development-environment):** Capture the editor's container status, running services, and CARLOS sign-in page for a release/2026.08 local environment. Hide credentials and any host-specific paths.
- **`DEV-TESTS-BROWSER` — [Testing and quality](Testing-and-quality):** Show the same behavior checked in a fictional patient’s browser view, including the saved result.
- **`DEV-TESTS-FOCUSED` — [Testing and quality](Testing-and-quality):** Show a focused test command, test name, and pass or fail summary without secrets.

## Shared help

- **`SH-DOWNTIME-ACCESS` — [When CARLOS is unavailable](Downtime-and-return-to-service):** Show a successful sign-in and fictional chart header during a return-to-service check.
- **`SH-DOWNTIME-FOLLOWUP` — [When CARLOS is unavailable](Downtime-and-return-to-service):** Show a fictional follow-up item after reconciliation, with its owner and resolved state. Do not use real downtime records.
- **`SH-DOWNTIME-OUTPUT` — [When CARLOS is unavailable](Downtime-and-return-to-service):** Show a saved fictional form and its PDF or print preview after service returns.
- **`SH-PROBLEMS-ACCESS` — [Help with common problems](Common-problems):** Show a fictional staff account whose missing menu is explained by its role, with no credentials visible.
- **`SH-PROBLEMS-FAX` — [Help with common problems](Common-problems):** Show a fictional pending or failed fax and the status staff can check before retrying.
- **`SH-PROBLEMS-PDF` — [Help with common problems](Common-problems):** Show a fictional eForm PDF failure or missing preview and the place staff can check whether the form itself saved.
- **`SH-QUICK-CHART` — [Quick reference for clinic work](Training-and-quick-reference):** Show the fictional chart header and current encounter state.
- **`SH-QUICK-INBOX` — [Quick reference for clinic work](Training-and-quick-reference):** Show a fictional Inbox item with patient context and its review state.
- **`SH-QUICK-SCHEDULE` — [Quick reference for clinic work](Training-and-quick-reference):** Show a fictional schedule with date, provider, patient row, and route to the chart.
- **`SH-QUICK-TICKLER` — [Quick reference for clinic work](Training-and-quick-reference):** Show a fictional tickler with assignee, due date, and completion state.
- **`SH-RELEASE` — [Release notes](Release-notes):** Capture the release/2026.08 About page showing exact build identity and a matching GitHub release page showing the same version and asset list. Hide signed-in staff details.

[Writing guide and page templates](Writing-guide) · [Wiki design review](Wiki-design-review)
