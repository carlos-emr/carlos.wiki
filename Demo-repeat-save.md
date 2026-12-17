# I clicked twice. How many records did CARLOS save?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**[Sign in](Your-first-day#sign-in) to a [practice clinic](Practice-setup).** You’ll need Search and access to a practice schedule. These pictures use fictional records on the Ontario beta 11 candidate.

The best place to check a booking is the day sheet and its history. For a registration, start with a fresh search. You can follow the pictures without repeating any clicks yourself.

## Check a booking

1. From **Schedule**, open the provider’s free time. Check the date and duration in **Make an Appointment**. Type the practice surname in **Patient** and use the search button.

![Make an Appointment with a practice surname entered in Patient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-book02.png)

2. Match the result to the intended record and bring it back to the booking. Check the selected name before using **Add Appointment** once.

![One search result with the fictional patient’s number and date of birth](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-book03.png)

![The selected practice patient above Add Appointment and Group Appt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-book04.png)

3. Go back to the same provider and day. If necessary refresh the day sheet. Open the row and compare **M → Appointment History** for the same start and end times. Check the [display filters](Demo-day-sheet-filter) if a row seems to have vanished.

![One new appointment line on the practice schedule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-book05.png)

In this test, a double-click produced one booking. In a separate slot, pressing Enter twice also produced one. They were two different appointments. A second visit to a fresh booking form can create another entry.

## Check a registration

In **Search**, look for the fictional surname before opening a new form. Our second exercise used a name ending in **-EN**.

![Empty result for the second practice surname before registration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-reg11.png)

Enter the test details once and choose **Add Record**. If the window closes or you’re unsure what happened, return to **Search**. Don’t start another registration to find out.

![The second practice registration with a surname ending in EN and birth date entered](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-regenentries.png)

![Add Record beside the search and back controls on the registration form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-regenbutton.png)

Compare the search result with the original entries. Look for a new **Demographic No.** Here the number is **3238**. Open it to confirm the details. If several numbers look possible, use the [duplicate record guide](Duplicate-records-and-consent).

![One matching registered record numbered 3238](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-regenfound.png)

**Why count records?** One double-Enter test sent two requests and stored one registration. In the pictured repeat, one request arrived and one row was saved. The guard on supported forms recognizes a repeat from the same open form. It can’t tell that someone typed the same details into a new one.

## If the heading says Submission status

These are the three English messages in this build. You may also see the normal result again when CARLOS already knows the outcome.

| Message | Where to look next |
|---|---|
| “This form is still being saved from an earlier click. Nothing more was saved. Wait a moment, then check the record before you submit it again.” | Give the original window time to finish. Check the schedule or the new patient search. |
| “This form was already submitted, but whether that save finished could not be confirmed. Nothing more was saved. Check the record before you submit it again.” | Check for the original entry. A missing confirmation leaves that first attempt unresolved. If unsure, ask support to check the action and time. |
| “This form can no longer be submitted because it is out of date (it was opened in an earlier session or for another record, or it expired). Nothing was saved. Go back to copy your entries, then open the form again.” | Check which record is open. Recover only the intended entries within your approved workspace. Verify what is stored before starting a fresh form. |

The message wording comes from the application. The pictured attempts finished without those warnings. For **Patient record not saved**, use [the two-editor comparison](Demo-two-edits) instead.

[Return to the schedule](Tip-back-to-schedule) · [Log out](Your-first-day#log-out) · [Choose another demo](Guided-demos)
