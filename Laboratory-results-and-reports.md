# Find, match and review an incoming report

[Home](Home) / [Clinical staff](Clinical-staff) / [Team coverage](Follow-up-and-team-coverage)

Open **Inbox** from the schedule. Check whose work you are viewing before changing filters. A missing row can reflect a filter, an unmatched patient, a routing issue or a report that has not arrived.

## Find the right version

![Inbox toolbar showing Incoming Docs, Doc Upload, Acknowledged today and the left Search tab](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox.png)

*The demo queue is empty. Check the filters before deciding a report is missing. · Beta11 demo*

1. In list mode, check provider, status, category and dates. Choose **Specific Patients** to narrow by surname and health number. Compare the full identifiers in the opened report because a search can match part of a number.
2. Select **Search**. Check the date basis used by the clinic. An April observation received in May may fall in a different search period depending on whether the system uses service or observation dates, or received or created dates.
3. To find older reviewed items choose **Acknowledged** in the search panel. The toolbar's **Acknowledged today** toggle is for acknowledgements made today. For broader coverage use **Any provider** only where authorised.
4. Open the row and confirm patient, source, ordering or responsible provider, specimen or observation date and report status. Compare the current and previous versions, corrected values, comments, critical flags and attachments. An earlier acknowledgement cannot tell you whether anyone reviewed the correction.

![Inbox Search expanded with linked provider, patient, range, type, review status and result filters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox-filters.png)

*Read each filter from top to bottom. The Search button near the bottom applies the selection.*

![Populated training Inbox showing document, lab and HRM counts and result rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/inbox-any.png)

*In this example, the wider authorized search returned documents, labs and hospital reports. Confirm the assigned reviewer before acting.*

<details>
<summary>Show an opened lab report</summary>

![A fictional laboratory report with version choices, patient assignment, result status and review controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lab-display.png)

*Compare the version, observation and download dates with the relevant request. The fictional results are for navigation practice only.*

</details>

## If a report is unmatched

Check the matching state in the report. The matching window can search for an existing demographic. Use independent identifiers and verify the actual report against the Master Record. Avoid relying on colour or selecting the first similar name. If the match is ambiguous, keep it unresolved and contact the person responsible for reconciliation.

Where registration is required, [check for an existing record](Patient-registration) before starting a new chart. A suspected incorrect match should go through the clinic's correction and privacy process. Keep the source report available to the authorised reviewer.

<details>
<summary>Show an incoming hospital report</summary>

![Fictional HRM report with demographics, linked chart, assigned providers and report class](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/hospital-report.png)

*Review the reported identity alongside the linked patient and assigned providers. Escalate discrepancies before review or filing.*

</details>

## Record review and follow-up

- Opening a report may change its read state. Use the review or acknowledgement control only for the action you actually completed. Refresh the relevant queue and check the resulting state for the intended provider.
- When forwarding, check the destination and the receipt for the **selected report**. Do not infer receipt from a different item or assume all reviewers' states changed.
- Record the clinical interpretation and response in the appropriate chart entry. For work that remains, create a patient-linked [tickler](Messages-and-ticklers) with an owner and due date. Attach the report where appropriate and verify that the recipient can open it.
- For a missing expected result, compare the date range, category, alternate review states, patient chart and unmatched intake. Use the clinic's escalation procedure for urgent or overdue results. Ask technical support to investigate the feed if needed.

[Check provider routing](Inbox-routing-and-coverage) · [Document intake](Documents-and-faxes) · [Patient contact](Patient-contact-and-follow-up) · [Clinical handover](Follow-up-and-team-coverage) · [Integrations](Integrations-and-services)
