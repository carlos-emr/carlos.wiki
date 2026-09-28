# Privacy and audit

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Clinic administration](Clinic-administration)

CARLOS audit and security views can show when an account accessed or changed information. The report is a source of event details, including user, patient, time, and action; it does not by itself explain why an event happened. Your clinic’s privacy process determines who may review the report and how a concern is investigated.

## Find an event

Open the audit or security report with an account authorized for that view. Use its available filters to narrow the user, patient, date range, or event type, then read the matching entries. A row may give an account, timestamp, and action. Where the application offers a detail view, open it to see what the event describes before comparing it with another record.

> **SCREENSHOT NEEDED — CL-AUDIT:** Capture the release/2026.08 security or audit report with synthetic user and patient identifiers. Show its filters and event columns, while hiding IP addresses and any real account information.

## Understand what the report can show

The audit report records application events; it cannot establish a person’s purpose from one row. Chart history, account role, and surrounding events can provide more context for an authorized review. [Accounts, roles, and access](Accounts-roles-and-access) explains the application permissions shown to an administrator. Technical staff use [Server security](Server-security) for server-side logs, which are separate from the application audit view.

## Related pages

[Accounts, roles, and access](Accounts-roles-and-access)

**For your technical support team:** [Server security](Server-security).

[Correct a chart entry](Chart-corrections)
