# Find an incoming report in the Inbox

[Home](Home) / [Clinical staff](Clinical-staff) / [Tickler Manager](Follow-up-and-team-coverage)

**Starting here?** [Sign in with your own account](Your-first-day#sign-in), then choose **Inbox** above the day sheet. [Find the Inbox controls](Inbox-controls).

**No practice records yet?** [Try a first session with an empty search](Demo-first-session).

[One report in two Inboxes](Demo-two-inboxes) · [Open v1 and v2](Demo-report-versions) · [Check a paperclip](Demo-tickler-file)

[Check the Inbox count](Tip-inbox-count) · [See completed ticklers](Tip-completed-ticklers) · [Try a lab macro](Demo-macro)

Open **Inbox** from the schedule. Check whose work you are viewing before changing filters. A missing row can reflect a filter, an unmatched patient, a routing issue or a report that has not arrived.

## Find the right version

![Inbox toolbar showing Incoming Docs, Doc Upload, Acknowledged today and the left Search tab](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox.png)

*The demo queue is empty. Check the filters before deciding a report is missing. · Beta11 demo*

1. In list mode, check provider, status, category and dates. **Specific Patients** narrows the list by surname and health number. A search can match part of a number.
2. Click **Search**. An April observation received in May can fall in either month depending on whether the search uses service or observation dates, or received or created dates.
3. **Acknowledged** in the search panel includes older items. The **Acknowledged today** toolbar toggle is limited to today’s acknowledgements. **Any provider** broadens the provider filter within your permissions.
4. Open the row to see the report header, dates, comments, flags and attachments. A corrected version can have a different status from an earlier one.

![Inbox Search expanded with linked provider, patient, range, type, review status and result filters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox-filters.png)

*Read each filter from top to bottom. The Search button near the bottom applies the selection.*

![Populated training Inbox showing document, lab and HRM counts and result rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox-any.png)

*This search returned documents, lab reports and hospital reports in the same list.*

<details>
<summary>Show an opened lab report</summary>

![A fictional laboratory report with version choices, patient assignment, result status and review controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lab-display.png)

*Compare the version, observation and download dates with the relevant request. The fictional results are for navigation practice only.*

</details>

## If a report is unmatched

The matching window searches the [Master Record](Master-Record-and-addresses) list. The name and identifiers on the incoming report come from the sender. The patient linked in CARLOS appears separately.

For search by another identifier or by part of a birth date, see [Patient Search](Patient-registration).

<details>
<summary>Show an incoming hospital report</summary>

![Fictional HRM report with demographics, linked chart, assigned providers and report class](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/hospital-report.png)

*The hospital report shows the reported identity, linked patient and assigned providers.*

</details>

## Read, acknowledged and forwarded

Opening an item can change its read state. **Acknowledged** is a separate status. Refresh the list under the same provider and check the status filter to see where the row appears.

Forwarding applies to the selected report. The recipient and receipt apply to that item. For automatic forwarding and the responsible provider setting, see [Inbox routing](Inbox-routing-and-coverage).

You can also [link a report to a tickler](Follow-up-and-team-coverage) from the attachment picker. The tickler’s service date and assignee are stored on that task.

[Check provider routing](Inbox-routing-and-coverage) · [Document intake](Documents-and-faxes) · [Patient contact](Patient-contact-and-follow-up) · [Tickler attachments](Follow-up-and-team-coverage) · [Integrations](Integrations-and-services)

## More illustrated guides

- [Find your way around the Inbox](Inbox-controls)
- [File, Forward and Acknowledge in the Inbox](Inbox-item-status)
- [Why doesn’t the Inbox count match my list?](Tip-inbox-count)

## Try a report in the training system

- [Where does a manually entered lab result go?](Create-a-lab-result)
- [Find a practice result three different ways](Demo-lab-views)
- [Look at one result across dates](Cumulative-results)
- [Make a lab macro and check its two results](Lab-macros)
- [See the ticklers attached to one lab](Lab-linked-ticklers)
- [Read the HRM list and open a report](Hospital-reports)
- [Give a hospital report a searchable description](Demo-HRM)

## Messages, ticklers and consultations

**Ticklers**

- [Send a message or assign a tickler](Messages-and-ticklers)
- [Give a tickler a date and a reusable line of text](Tickler-shortcuts)
- [Which ticklers did Check All select?](Tickler-bulk-actions)

**Messages and email**

- [Where does a message show the patient?](Messenger-and-patient-links)
- [Attach a chart item to a message](Messenger-attachments)
- [Put a group of names in Messenger](Messenger-groups)
- [Put a linked message into the chart editor](Message-to-chart)
- [What to check in the CARLOS email window](Email-from-an-eForm)
- [Find a missing sender and review failed emails](Outgoing-email)

**Consultations**

- [Find a consultation and open its attachments](Referrals-and-consultations)
- [Find the date, appointment instructions and last update on a request](Consult-dates)
- [Read the status letters in Consultations](Consult-status)
- [Why isn’t a consultant on the list?](Consultation-directory)

## Find the right list

- [What did the Inbox search include?](Inbox-search-panel)

## Check who received a document

- [I have a PDF. Which window should I check?](Document-destination)
