# Review access and handle a privacy concern

[Home](Home) / [Clinic administration](Clinic-administration)

If a chart opened for the wrong person or a document went to an unexpected recipient, stop the disclosure where possible and contact the clinic’s designated privacy lead promptly. Follow local incident and notification procedures. Use the approved incident channel, never a public issue or the wiki.

## Reconstruct an event

An authorized reviewer should define the question before searching. For example, “Which account opened the disputed record during the afternoon shift?” Keep the search window as small as practical.

1. Open **Administration → System Reports → Security Log Report**.
2. Choose the provider and the start and end dates. The end date is included. **Content Type → Admin** covers all content types in beta11. **Log in** narrows the report to sign-in events. Select **Run Report**. Record the selected filters, clinic time zone and time the report was generated.
3. Compare the event time, account, action, content, keyword, IP address and demographic number where populated. Confirm the patient using the internal record identifier. Several staff may share a workstation or network address.
4. Compare the sequence with the appointment, coverage assignment, chart history or [fax status](Fax-setup-and-delivery). Separate what the log shows from any explanation supplied later.
5. Preserve only the required evidence in restricted storage. Record who reviewed it, decisions, follow-up owner and review date. Keep the original events intact.

![Log Admin Report with provider, content type and date filters above empty results](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/audit.png)

*Choose Log in for sign-in events only. · Beta11 demo*

## Read the limits of the report

| Observation | Next check |
| --- | --- |
| A chart was opened | Review authorization and work context. An event cannot establish purpose. |
| No matching row | Confirm dates, time zone, filters, account and event type. Ask the operator about log coverage and retention. |
| A change appears under an unexpected account | Preserve the sequence and check account associations, shift handover and related chart history. |
| A fax was queued | Look up the actual destination and final outcome before considering another send. |

**Purge Audit Log** affects retained evidence. Keep it out of troubleshooting. Technical staff can correlate [server logs](Server-security) under the same confidentiality controls. Restrict access to reports, exported files, downloaded PDFs and printouts as carefully as access to the chart.

[Report filter behaviour in beta11](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/admin/web/LogReport2Action.java) · [Account changes](Accounts-roles-and-access) · [Chart corrections](Chart-corrections) · [Patient record requests](Patient-record-requests)
