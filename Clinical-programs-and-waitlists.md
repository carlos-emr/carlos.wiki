# Refer to a clinical program and follow the waitlist

[Home](Home) / [Clinical staff](Clinical-staff) / [Clinic administration](Clinic-administration)

Use this workflow for a patient entering a program managed within CARLOS. To send a request to a consultant and track a reply, use [consultations](Referrals-and-consultations).

## Start from the patient

1. Open the [Master Record](Master-Record-and-addresses). Locate **Clinical Programs**. Check for an existing referral or enrolment for the same service.
2. Choose **+ Refer to Program**. Confirm the patient on the new form. Select the program and the priority authorized by the reviewing clinician. Confirm whether the program lead or another eligible team member should receive it.
3. Enter the reason and necessary referral notes. Review confidentiality and the intended team before choosing **Submit Referral**.
4. Reopen the patient summary and check the program queue. Confirm the recorded state and owner. If the program or patient is unavailable, ask the program administrator to check site eligibility, staffing, access and existing membership before trying again.

![Refer Patient to Clinical Program with program, priority, assignee, referral reason and notes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/refer.png)

*Check program and priority first. Review who will own follow-up and whether to create the optional tickler before Submit Referral.*

## Work the queue

Choose **Programs** on the schedule. Select **Program**, **Status** and **Assigned Provider**, then **Filter**. **Assigned to Me** limits the results. **All Active** groups people who are waitlisted, on hold or enrolled. A completed referral disappears from that view.

![Programs and Waitlist showing Program, Status and Assigned Provider selectors above an empty queue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/programs.png)

*All Active excludes completed referrals. · Beta11 demo*

| Current question | Action and check |
| --- | --- |
| Who is waiting? | Filter to **Waitlisted**. Review priority, waiting days, assignee and reason against the clinic’s intake plan. |
| Intake needs to pause | Use **Hold** when appropriate and arrange a dated review. Find the row under **On Hold**. Use **Resume** after the hold is resolved and verify the new state. |
| The team has accepted the person | Review capacity, staff assignment and start arrangements before **Enroll**. If a capacity warning appears, resolve the exception with the program lead before proceeding. |
| The referral will not proceed | Distinguish a declined referral from a withdrawal. Use the appropriate available action and find the row under its resulting status. |
| Care in the program has ended | Confirm handoff and follow-up, then use **Complete** on the enrolled row. Recheck using the **Completed** filter. |

Changing the queue does not communicate the plan to the patient. Record [contact](Patient-contact-and-follow-up) and assign any remaining [tickler](Messages-and-ticklers).

## Set up and review a program

An authorized administrator can open **Administration → System Management → Clinical Programs**. Review program name, description, site, capacity, lead provider, waitlist, confidentiality and active status. Choose **Save Program**. Use **Add Provider to Program** to check eligible staff and the lead. Verify visibility with an ordinary program account. Plan a staffing handoff before removing a member or deactivating the program.

Use **Report → Program Activity & Waitlist Report** to review a selected program and date range. Compare with the queue using the same access scope. Distinguish activity within the period from the number of patients currently waiting. Resolve discrepancies with the program lead.

<details>
<summary>Show the program activity report</summary>

![Program Activity and Waitlist Report with date range, program filter and aggregate columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/program-report.png)

*An empty report applies to the selected period and accessible programs. Confirm both before exporting aggregate figures.*

</details>

[Access and roles](Accounts-roles-and-access) · [Program workflow checks](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/clinical-program-retirement-checks.md)
