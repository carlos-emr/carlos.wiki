# Set up SRFax and reconcile delivery

[Home](Home) / [Clinic administration](Clinic-administration) / [Documents and faxes](Documents-and-faxes)

**Practice demo** · [Read the three simulated states for one job](Demo-fax-status)

**SRFax is the supported fax transport in beta 11.** A clinical user can prepare a fax without being able to inspect the queue. Arrange a handoff to someone who can check **Administration → Faxes → Manage Faxes**.

![Faxes menu with Configure Fax and Manage Faxes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-fax-menu.png)

*Choose **Configure Fax** for a line or queue setting. Choose **Manage Faxes** to look for an attempt.*

## Before replacing an older service

Pause new outgoing work and account for the old service's remote inbox, local PDFs, queued submissions, delivery receipts and cancellations. Arrange a way to monitor late arrivals. Stop old fax workers on every node during the transition. An old worker restarted during rollback could still transmit a queued item.

Open **Administration → Faxes → Configure Fax**. Blocked accounts appear in a migration table. Counts for accounts sharing a line can describe the same work. Check unreadable folders before assuming a missing total is zero. Retired accounts and their histories remain, and their queued work does not move to SRFax.

## Configure a line

1. Use the empty form or **Add SRFax account**. Choose a unique line. A number attached to a retired account can remain blocked even when that account is inactive. Preserve old accounts while reconciling their history.
2. Give the account a recognisable name. Enter the **numeric** SRFax account number, account password, assigned ten-digit fax number and sender or notification email in their respective fields. The email is for notifications. Leave the existing password mask unchanged to keep the stored password.
3. Choose **Test SRFax connection**. This contacts the provider with the entered settings and leaves the configuration unsaved. If rejected, check the number and password privately and ask technical support to verify outbound connectivity.
4. Set **Enable Fax Gateway** to Enabled. Choose **Poll for incoming faxes** if the account should receive them. Check the destination Inbox queue and choose **Save Configuration**.
5. With scheduler access, check for **Scheduler Running** and review the last error after polling. Use an approved test destination and fictional material to verify outbound delivery and receipt into the configured document queue independently.

### Read the training screen

Look at **Scheduler Status** first. In this example there are no active accounts and **Last Poll Cycle** says **Never**. **Last Scheduler Error** says **None**, even though the scheduler hasn’t polled a line yet.

![Scheduler Health Status showing Scheduler Idle, no active fax accounts and Last Poll Cycle Never](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-fax-idle.png)

Further down, **Enable Fax Gateway** and **Poll for incoming faxes** have separate controls. **Inbox Queue** indicates where incoming work goes. On this isolated installation we left the gateway disabled and didn’t contact the service.

![Disabled gateway with the Inbox Queue, polling checkbox, Test SRFax connection and Save Configuration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-fax-line-controls.png)

## Decide what a status proves

Scroll below the search controls to **Fax status definitions**. Read the whole description. For example, **RESOLVED** is what appears when an error is dismissed with **Mark Complete**. You still need the actual outcome of the attempt.

![Built-in fax status definitions including WAITING, SENT, COMPLETE, ERROR and RESOLVED](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-fax-status-definitions.png)

Use **From** and **To** to limit the search dates. Verify destination, provider, team and status filters before **Fetch Faxes**. A zero count with narrow filters does not rule out an existing attempt.

![Manage Faxes showing date, number, provider and status filters plus the status definitions](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/fax.png)

*Search for the original job before arranging another transmission. · Beta11 demo*

| Status in Manage Faxes | What it records |
| --- | --- |
| WAITING → SENT → COMPLETE | Waiting for transfer, accepted by the gateway, then fully processed by the gateway. Check the receipt for the intended destination. |
| ERROR or UNKNOWN | A failure or an undetermined outcome. Check the provider history before retrying. |
| RESOLVED | Someone dismissed an error with **Mark Complete**. This does not establish successful transmission. |
| CANCELLED or RE-SENT | A cancellation or another attempt. Match the time and outcome to the correct job. |
| RECEIVED | Inbound fax. Preview with **View** and verify its destination in document intake. |

## Reconcile an attempt

Open **Manage Faxes**, choose the dates and a status, then click **Fetch Faxes**. In this example we used **WAITING** on a single day. Look under the buttons for the recipient, status and message columns. No matching attempt appeared here. Check the date range and other statuses before drawing a conclusion.

![Search Faxes with one day in both date fields, WAITING selected and an empty results table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-fax-filtered-attempts.png)

| Evidence | Action |
| --- | --- |
| Saved form or prescription | Verify the source and selected attachments. Look for a distinct queue entry. |
| Queued or waiting | Confirm line, destination, submission time and provider reference in Manage Faxes. Check the original job before initiating another send. |
| Error or no provider ID | Check the remote provider record. A missing receipt leaves delivery uncertain. Reconcile with an authorised operator before any manual retry. |
| Old blocked WAITING job without a provider ID | After reconciling the old service, an administrator can use **Cancel locally**. That retires only the local row. |
| Delivery confirmed | The destination and job refer to this fax attempt. A reply, booking or [tickler](Messages-and-ticklers) has a separate record. |

## Confirm permissions

Clinical sending uses `_fax`. Status search needs `_admin.fax` read, while changing settings and queue actions need write. Scheduler controls use `_admin.fax.restart`. Keep account credentials, recipient numbers and fax contents out of screenshots and tickets.

[Transport and permissions reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/fax-provider-configuration-and-ux.md) · [Check converted numbers](Phone-and-fax-review) · [Referral follow-up](Referrals-and-consultations)
