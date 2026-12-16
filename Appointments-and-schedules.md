# Book, move and cancel appointments

[Home](Home) / [Office staff](Office-staff) / [Patient registration](Patient-registration)

Start with the **date, provider and site** on the day sheet. If the screen shows a group, check the column as well as the time. An available time opens a booking editor. A booked row contains separate links for the appointment, status and chart.

Need a free half hour? [Search for a slot](Find-an-open-appointment). Have the same booking every Tuesday? [See the repeat window and the dates it creates](Repeat-appointments).

## See more on the day sheet

Click the asterisk beside the provider to show the reason alongside the booking. In this example the appointment now reads “Follow-up”. The time and the row links stay put.

![Day sheet with the appointment reason visible beside the row of shortcuts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/office-reasons.png)

*For a separate list you can print, see the [day sheet report](Day-sheet-report).*

<details>
<summary>Show Month view</summary>

![Month view with a strip of dates above two monthly calendars](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/month-view.png)

*Month is beside Today in the schedule toolbar.*

</details>

## Make a booking

![Make an Appointment showing start time, duration, patient search, status and Add Appointment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/appointment.png)

*The selected slot supplies the initial date and time. · Beta11 demo*

1. Choose an available time. In **Make an Appointment**, verify the prefilled date, start time and provider before searching for the patient.
2. Type the name and use the matching suggestion or the search results. Compare identifiers, choose the correct patient and verify the patient now shown in the editor. If uncertain, [search the Master Record](Patient-registration) first.
3. Select **Type** and check the duration, resulting end time, location and reason. Use a positive duration that fits the planned slot. Schedule notes may be visible to the wider team. Use the chart for clinical detail.
4. Choose **Add Appointment** once. Return to the day sheet and find the new row. If the window closes without refreshing the sheet, refresh the intended date and search the patient's appointments before trying again.

![Patient search during booking with a matching row, birth date and provider](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/pick-patient.png)

*Choose the patient only after confirming two identifiers. A single match still needs checking.*

![Appointment editor with a selected fictional patient and a 30-minute follow-up at 9 am](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/booking-ready.png)

*Before saving, check the date, doctor, duration, patient and reason. Add Appointment is below the reason.*

![New follow-up on the day sheet in the selected provider’s 9 am slot](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/day-booked.png)

*After saving, find the patient in the intended column and check the occupied time.*

## Change the time or record arrival

Open the appointment link to edit the existing booking. Compare the original start and end times with the intended change, save the update and review the affected day sheets. Use **Update & Receipt** when the patient needs a receipt for the appointment. Review the patient, time and date on the generated PDF before printing. When moving between providers or using cut and paste, verify the destination patient and chart link and make sure the source is accounted for. A copy creates another booking. Avoid using it for a simple move.

![Edit an Appointment showing Update Appt, Update and Receipt, Delete Appt and Cancel Appt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/edit-visit.png)

*Use Update Appt for an ordinary change. Check the action label carefully before cancelling a visit.*

The status link on the day sheet **changes** the booking state when activated. Check the current status before clicking it. Where available use the editor's **Status** menu to select the intended state directly. For arrival, confirm that the clinic's arrival indicator appears on the correct row. Avoid cycling through statuses to discover their meanings.

## Cancel one visit

Open the existing booking and use **Cancel Appt** or the cancellation status defined by the clinic. Review any warning about a billed appointment with the billing team. Verify the saved state using a view that includes cancelled appointments. **Delete Appt** removes a booking and is a different operation. For a series, check the affected dates and review the next occurrence separately.

<details>
<summary>Show the saved visit in Master Record → Appointment History</summary>

![Appointment History showing a follow-up from 09:00 through 09:29 with status To Do](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/appointment-history.png)

*The same 30-minute booking appears here with an inclusive end minute. Check the date, provider and status together.*

</details>

| Problem | Check first |
| --- | --- |
| Wrong provider's slot | Check the date, group column, site and provider in the editor before saving. |
| No expected hours | Check holidays and the applied [schedule period](Clinic-configuration). |
| Booking disappeared | Check date, provider, hide-cancelled setting and the patient's appointment history. |
| Visit was billed before the change | Reconcile [billing history](Billing-and-payments) separately. |
| A reminder linked to the patient | [Tickler Manager](Follow-up-and-team-coverage) uses its own service date and status. |

[M, E and Rx](Patient-visit-walkthrough) · [Patient contact](Patient-contact-and-follow-up) · [Training](Practice-clinic)

## More illustrated guides

- [Where did my appointment go?](Tip-missing-appointment)
- [What do the letters on the schedule mean?](Tip-schedule-letters)
- [Set up a provider’s first week](Build-a-provider-schedule)
- [Change one day, leave the rest of the week alone](Schedule-exceptions)
