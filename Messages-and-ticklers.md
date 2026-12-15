# Send a message or assign a tickler

[Home](Home) / [Office staff](Office-staff) / [Follow-up and coverage](Follow-up-and-team-coverage)

Use **Msg** for a conversation. A **tickler** keeps a specific action visible by assignee, date, priority and status. For example, a colleague might answer a question about an appointment in a message while the task to confirm its new time remains open.

## Send a patient-related message

![Messenger Inbox with Compose Message, Sent Messages and Deleted Messages links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/messages.png)

*Use Msg to find a conversation. · Beta11 demo*

1. Open **Msg → Compose Message** from the schedule or the **Messenger +** entry in a patient's chart. Check the patient link explicitly. A subject line containing a name cannot establish a chart link.
2. Review the selected recipients, especially similar names, groups and covering providers. Include only the information needed for the work and a clear request.
3. Send once. Inspect the sent item for the recipient and patient context. If the window closed unexpectedly, check the sent list before repeating the send.
4. A reply or read state cannot establish that a requested action is complete. Document clinical content using the clinic's chart workflow and assign any outstanding action.

![Compose Message editor with recipients, subject, message body, patient link and send buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/compose.png)

*Check the recipient list on the left and the selected demographic below the message before sending.*

## Create a tickler that a colleague can find

1. From the correct Master Record open **Tickler → Add Tickler**. Verify the linked patient.
2. Write one requested action and how completion will be recognised. Choose the service date, priority and assignee. Recheck the assignee if you changed the patient or relied on the responsible provider default.
3. Where needed use the attachment picker for this patient's documents, labs, eForms, encounter forms or hospital reports. Check the selected titles and dates. An attachment link respects the recipient's record access.
4. Save once. Open the tickler list, set the date range to include the service date, select the intended assignee and active status, and find the item. Reopen it to verify the message, priority and links.

![Add Tickler showing service date, priority, assignee, attachments and an example appointment reminder](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tickler.png)

*The reminder still needs to be saved. Check the task list afterward. · Beta11 demo*

![Saved active tickler showing the requested action, service date and assigned provider](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tickler-saved.png)

*The saved row should be visible under the intended assignee and date filter.*

## Update, hand over and complete

Open the tickler from its row. Add an update as a comment so the initial request stays clear. Adjust the date or assignment if the work has moved. Choose **Update** where offered and reopen with the new filters. A forwarded task can disappear from the previous assignee's view.

![Edit Tickler with the original request above a new message and the status panel](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tickler-update.png)

*Add a dated update and keep the task active while a response is outstanding.*

Once the action is accounted for, record the outcome, choose the completed status and save the change. Check the completed view if the item disappears from the active list. For bulk actions review the selected rows and current filters again just before confirming.

**Restricted attachment** means the reader may lack permission for that type. A refiled item can disappear if it belongs to a different chart. Ask the owner to check the original and intended patient. Avoid copying restricted content into a message to work around access.

[Lab reports](Laboratory-results-and-reports) · [Referrals](Referrals-and-consultations) · [Patient contact](Patient-contact-and-follow-up) · [Attachments reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/tickler-attachments.md)
