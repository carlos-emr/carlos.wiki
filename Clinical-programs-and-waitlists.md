# Find a program, a referral or a waitlist

[Home](Home) / [Master Record](Master-Record-and-addresses) / [Clinic administration](Clinic-administration)

The **Programs** link at the top of the schedule opens the queue. **Clinical Programs** on a Master Record shows one patient’s entries. The similarly named screen under **Administration** is where the programs themselves are set up.

## Open the form from a patient’s record

Find **Clinical Programs** in the Master Record. **+ Refer to Program** opens a form with the program, priority, assignee, reason and notes. **Submit Referral** saves the entry.

![Refer Patient to Clinical Program with program, priority, assignee, referral reason and notes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/refer.png)

*A program lead can appear as the default assignee. The optional tickler control depends on the program settings.*

## Find a row in the queue

Open **Programs** on the schedule. Set **Program**, **Status** and **Assigned Provider**, then choose **Filter**. **Assigned to Me** narrows the list to your account.

![Programs and Waitlist with three selectors above an empty queue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/programs.png)

*All Active includes waitlisted, on-hold and enrolled entries. Completed entries have their own filter.*

| Look here | What you’ll find |
| --- | --- |
| **Waitlisted** | Priority, waiting days, assignee and reason. |
| **On Hold** | Rows moved with **Hold**. **Resume** takes a row off hold. |
| **Enrolled** | Enrolments created with **Enroll**. A program with a capacity limit can show a warning. |
| **Completed** | Entries moved out of the active list by **Complete**. |

## Why is the program list empty?

Open **Administration → System Management → Clinical Programs** with a program administrator’s account. In our training clinic no programs had been set up. That’s why the screen has headings and an **Add Program** button without any rows.

![Clinical Programs showing No clinical programs configured yet and Add Program](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/program-empty.png)

*The list has separate columns for enrolment, capacity, waitlist, privacy and status.*

Click **Add Program**. The form includes **Program Name**, optional **Capacity**, **Description** and **Default Lead Provider**. **Save Program** saves the settings. On an existing program, **Add Provider to Program** is where to look for staff membership.

![New Clinical Program with capacity, lead provider, waitlist, confidentiality and active settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/new-program.png)

*Enable Waitlist Queue and Confidential Program are separate boxes.*

**Confidential Program** restricts detail to assigned staff and disables ticklers. When a confidential program is full, referrals from outside its staff wait for staff review even with **Enable Waitlist Queue** switched off.

## Count activity for a date range

Use **Report → Program Activity & Waitlist Report** or the **Activity & Waitlist Report** button on the program list. A count for a period can differ from the number currently in the queue.

![Program Activity and Waitlist Report with date range, program filter and aggregate columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/program-report.png)

*The report uses the period and the programs visible to this account.*

[Access and roles](Accounts-roles-and-access) · [Consultations](Referrals-and-consultations) · [Program checks](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/clinical-program-retirement-checks.md)
