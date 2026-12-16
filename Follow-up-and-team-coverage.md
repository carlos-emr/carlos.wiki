# Find a tickler, its attachments and its notes

[Home](Home) / [Messages and ticklers](Messages-and-ticklers)

**Multisite practice.** [Track two ticklers through the clinic and assignee filters](Demo-two-sites).

**Practice demo** · [Open the assignee’s paperclip and check the file](Demo-tickler-file)

There are two searches on this screen. If you’re looking for a tickler for next week, start at the top. Typing in the little box above the list only narrows the rows you already have.

## Bring the right dates into view

1. Open **Tickler** on the schedule. Check **To** first. In this example it ends today, so next week’s reminders are out of view.
2. Set **From** and **To** around the **Service Date**, or click **View All** beside Service Date for a wider view.
3. Set **Assigned To** for the person who has the task. **Creator** is the person who entered it. **MRP** refers to the patient’s most responsible provider.
4. Check **Filter**. The example shows **Active**. Click the blue **Search** button. **Save Settings** is beside it if you want to keep your choices.

![Tickler Manager with the To date, three provider selectors, Active filter and blue Search button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tick-default.png)

*The table shows Service Date and Date of Message in separate columns. A reminder entered today can have a later service date.*

## Find a word in those rows

Type part of the reminder in **Search** just above the table. Here, typing `appointment` reduces two rows to one. Clear the word to see the other row again.

![The table search contains appointment and the count shows one row filtered from two](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tick-query.png)

*If you change Assigned To and still get an empty table, check this little box too.*

## What does Save and Close save?

In **Add Tickler**, open **Manage Attachments**. Each heading groups items from the linked patient. Expand the section you want and use the checkboxes. The right side is the preview area.

![Manage Attachments with document checkboxes, lab entries and Save and Close at top right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tick-attach.png)

*Ticking the Documents heading in the training chart selected eight entries at once.*

Click **Save and Close** to return to the editor. The number beside **Manage Attachments** and the list underneath show what came back. You’re still editing the tickler. The reminder has its own **Save** button further down.

![Add Tickler after closing the attachment picker with eight items listed under Documents](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tick-ready.png)

*The counter is handy when the list extends below the window.*

## Why did a small note box open?

The blue **Add Encounter Note** shortcut on a row opens **Edit Tickler Note**. There’s a text area and a line for the date, revision and editor. To change the assignment, status or message instead, open the [tickler editor](Messages-and-ticklers).

![Edit Tickler Note window over the dimmed Tickler Manager](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tick-note.png)

*This small window has its own Save and Cancel controls.*

[Messenger and patient links](Messenger-and-patient-links) · [Patient contact details](Patient-contact-and-follow-up) · [Inbox routing](Inbox-routing-and-coverage)

## More illustrated guides

- [Give a tickler a date and a reusable line of text](Tickler-shortcuts)
- [Which ticklers did Check All select?](Tickler-bulk-actions)
- [How do I find yesterday’s completed ticklers?](Tip-completed-ticklers)

## Which date did the search actually use?

Look again after you leave the date field. In this attempt, both **From** and **To** ended up at December 21. The December 23 task could never appear in that one-day range.

![Empty practice list with both ends of the date range set to December 21](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-follow-up-and-team-coverage-onedate.png)

We opened the search again, checked the end date, searched and typed the surname in the smaller box. The date of the message and the service date are different.

![Search with the later end date and one matching task](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-follow-up-and-team-coverage-tmonly.png)

[See all three searches side by side](Demo-task-search).
