# Work a recall list and check annual review plans

[Home](Home) / [Clinical staff](Clinical-staff) / [Preventions](Preventive-care-and-measurements)

A reminder is a starting point for reviewing the record. A patient can have a completed procedure, a pending result and an outstanding contact request at the same time.

## Build a reviewable list

1. Choose **Report → Ontario Prevention Report** on the Ontario demonstration installation from the schedule. Select the approved saved patient query, preventive item and **As Of** date. Record those criteria with the run date in the protected clinic workspace.
2. Choose **Run Report**. Check that the selected provider or population and the period are correct. Compare a few known records, including one with a recent entry and one with a future follow-up.
3. Before arranging contact, open the chart's **Preventions**. Compare the event date, status, result, prior contact attempts and any manually set next date. A result still pending can require a different follow-up from an overdue event.
4. Route uncertain cases to the responsible clinician. Use the approved contact process and assign the next action in a patient [tickler](Messages-and-ticklers). Report membership alone gives the team no assignee or due date.
5. Re-run with the same criteria after updating the underlying record. Investigate differences before distributing a new list. Keep only authorised working copies.

![Prevention Reporting with Patient Demographic Query, Prevention, As of and Run Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/recall-report.png)

*Record the query, preventive item and date so another reviewer can repeat the selection.*

## Why an item can look different

- A refusal, ineligible entry and completed dose are distinct. A manually chosen follow-up date can change when a reminder is due.
- A historical date may be incomplete. Check the source rather than inferring an exact day from an imported year or month.
- Day-sheet indicators depend on **Prevention Notification Settings**. A suppressed reminder can coexist with a recorded event. Check both the chart and the report.
- A reopened annual review plan narrows its sections to selected risks, applicable age and sex groups and items recorded as done or not applicable. A new plan offers the full risk list. Check the stored decisions before concluding a section was lost.

## After a clinic upgrade

Check an existing and a new annual review on a fictional chart. Compare one enabled and one suppressed notification with the day sheet. If the approved risk list or checklist differs across machines, have the operator verify the [planner configuration and backups](Upgrades-and-migration#preserve-clinic-settings-and-the-chart).

[Patient contact](Patient-contact-and-follow-up) · [Cover a colleague](Follow-up-and-team-coverage) · [Reporting and data quality](Reporting-and-data-quality)
