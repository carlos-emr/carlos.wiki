# Did CARLOS save that before the connection dropped?

[Home](Home) / [Help and support](Help-and-support) / [Server checks](Monitoring-and-troubleshooting)

**Practice demo** · [Compare an interrupted booking edit with a recovered note](Demo-save-check)

A spinning window after **Save**, **Send** or **Submit** leaves a question open. The server may have completed the action before the browser lost its connection. Check the saved list or history before repeating it.

**At the server?** [Find where the upgrade stopped](Upgrade-recovery) or [plan the return from a backup](Recovery-checkpoints#when-the-original-host-is-unavailable). Use one agreed writable system.

## While a window is stuck

Keep an editor with unsaved text open. A second tab can trigger a [note lock](Note-locks-and-recovery). Note the time, the screen name, the button you used and the error wording for support. Leave patient details out of public issue reports.

The operator can check whether the application, storage or an individual [connected service](Integrations-and-services) is unavailable. The time of the last [restored backup](Backups-and-recovery) matters if the database was restored. It can be earlier than the interruption.

## Where to look when CARLOS is back

| If you were on… | Look here |
| --- | --- |
| [Schedule](Appointments-and-schedules) | Appointment History, then the provider’s column on the original and new dates. |
| [eChart](Patient-chart-and-encounters) | Stored encounter text, the [revision number](Chart-corrections) and any recovered draft. |
| [Rx](Prescription-renewals) | Saved profile and Reprint history. [Manage Faxes](Fax-setup-and-delivery) has its own job list. |
| [Inbox](Laboratory-results-and-reports) | Date basis, status and received versions. [Routing](Inbox-routing-and-coverage) affects which provider sees a row. |
| [Messages](Messenger-and-patient-links) | Sent Messages. A [tickler](Follow-up-and-team-coverage) has a separate service date and status. |
| [Documents](Documents-and-faxes) and [forms](Forms-and-eForms) | Saved item, attachments, page count and preview. |
| [Billing](Billing-and-payments) | Saved bills, generated files and payer responses are separate records. |

If an item is still missing, [Help and support](Help-and-support) lists useful details for a report. For server recovery see [backups and recovery](Backups-and-recovery) and [upgrade recovery](Upgrade-recovery).
