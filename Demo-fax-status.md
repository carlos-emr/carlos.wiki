# The fax left Waiting. Where can I check it?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Ontario beta 11 practice copy · Fax queue access, a local test job and its date.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Administration → Faxes → Manage Faxes**. There is no need to send a fax.

If you repeat the same search after a status change, a row can disappear. Start with the time, recipient and type of document.

> **Simulation only.** The test used an inactive fax account, a fictional recipient and one staged queue row. It changed the stored status between searches to show the screens. No gateway or recipient was contacted. **There is no delivery receipt for this job.**

## Start wide

Choose **Administration → Faxes → Manage Faxes** with status-search access. Include the job’s date and select the fictional patient from the suggestions. Leave the provider, team and status filters broad at first. Run the search.

![Manage Faxes with the training patient selected and a list of several jobs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queuelist.png)

Scroll to the results. There are several attempts for the same person. We’ll follow **EFORM** at **12:00:00 on 16 December 2026**. Read the recipient and message as well as the patient.

![Several different fax types and states for one practice patient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queuerows.png)

## Follow the same row through three searches

Select **WAITING** and search. In this picture the message is **Training queue**. CARLOS has an outgoing row. It has no gateway confirmation.

![A single waiting eForm and the status definitions below the results](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queuewaiting.png)

The fixture now advances that same local row. Repeat the **WAITING** search. It comes back empty.

![An empty Waiting result once the example has moved on](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queueotherwaiting.png)

Change the status to **SENT**. The sample message says **Training job 72104**. We put the number in the test message so you can follow it in the pictures. A real gateway may use different wording.

![The same recipient, type and timestamp with the simulated job reference in Sent](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queuesent.png)

Select **COMPLETE** and search again. The timestamp and sample job reference agree. CARLOS describes this state as fully processed by the gateway. For this exercise the state was supplied locally.

![Completed sample row with the same training reference](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queuecomplete.png)

## What would count as a match?

Compare the details in your authorised delivery record with the same attempt. Keep the comparison in the clinic’s approved system.

| Compare | Our exercise |
| --- | --- |
| Recipient and destination | Fictional recipient only |
| Line, type and time | Test line, EFORM, 16 December at noon |
| Provider job reference | 72104, simulated |
| Matching receipt and final outcome | None supplied · **delivery unverified** |

A missing receipt leaves the outcome open. Before any retry, use the [reconciliation guide](Fax-setup-and-delivery) to check the remote record with the appropriate administrator.

## Three easy mix-ups

**UNKNOWN** means CARLOS could not establish the outcome. The controls in the Action column can record a finding. Their presence supplies no evidence about delivery.

![Unknown rows in the training account](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queueotherunknown.png)

**ERROR** is a failed attempt. A later action can change how the row is listed. **RESOLVED** means the error was dismissed.

![Two different error rows with their own dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queueothererror.png)

**RECEIVED** is an incoming item. Even for the same person, it does not confirm an outgoing fax.

![The separate incoming row under Received](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-fax-status-queueotherreceived.png)

[Set up SRFax and reconcile delivery](Fax-setup-and-delivery) · [Find a missing sender and review failed emails](Outgoing-email) · [Help and support](Help-and-support)

## Check the result and finish

Check the same job with its current filter, then clear the filter. Queue status alone doesn’t confirm receipt at a destination.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
