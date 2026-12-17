# Book, move and cancel appointments

[Home](Home) / [Office staff](Office-staff) / [Patient registration](Patient-registration)

**New to the grid?** [Find the controls](Schedule-controls) · [Try a calendar jump](Demo-calendar-hop) · [Check a row against the provider count](Demo-cancelled-row)

**Practice demo** · [Check the two status buttons and the day sheet count](Demo-booking-history)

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

[Why is Add Appointment missing?](Demo-held-slot) · [Check a booking after a repeated click](Demo-repeat-save#check-a-booking)

## Make a booking

![Make an Appointment showing start time, duration, patient search, status and Add Appointment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/appointment.png)

*The selected slot supplies the initial date and time. · Earlier beta 11 example*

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

### Follow Jo from 10:00 to 10:30

Here’s another way to pick a patient. In the training clinic we clicked the **10:00** slot on Tuesday, 22 December. The **09:00** appointment above it belongs to someone else.

![Tuesday 22 December on the day sheet with 09:00 occupied and an empty 10:00 slot](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-tuesday-open-time.png)

Start typing in **Patient**. There’s a suggestion just below the box. Check the name and date of birth before choosing it. For a patient without a record, see [how Ari’s details get back to the booking](Patient-registration#start-from-an-empty-appointment).

![Example-Rob typed in Patient with Jo’s full name, birth date and status in the suggestion below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-booking-suggestion.png)

Select the suggestion. Its name moves into the box. The time and duration still belong to the slot you opened.

![Jo selected for the 10:00 appointment with the original 15 minute duration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-booking-chosen.png)

We changed **Duration** to **30**, typed **Office tour** in **Reason** and **Main office** in **Location**. Check the top of the window once more, then click **Add Appointment**.

![Jo’s completed appointment editor with 30 minutes, Office tour and Main office before saving](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-booking-before-save.png)

Click the asterisk by the provider to display reasons. Jo now has the yellow row at **10:00**. The **09:00** row above it still says **Follow-up**.

![Tuesday’s day sheet with Follow-up at 09:00 and Office tour occupying 10:00 and 10:15](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-booking-two-reasons.png)

## Change the time or record arrival

Open the appointment link to edit the existing booking. Compare the original start and end times with the intended change, save the update and review the affected day sheets. Use **Update & Receipt** when the patient needs a receipt for the appointment. Review the patient, time and date on the generated PDF before printing. When moving between providers or using cut and paste, verify the destination patient and chart link and make sure the source is accounted for. A copy creates another booking. Avoid using it for a simple move.

![Edit an Appointment showing Update Appt, Update and Receipt, Delete Appt and Cancel Appt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/edit-visit.png)

*Use Update Appt for an ordinary change. Check the action label carefully before cancelling a visit.*

The status link on the day sheet **changes** the booking state when activated. Check the current status before clicking it. Where available use the editor's **Status** menu to select the intended state directly. For arrival, confirm that the clinic's arrival indicator appears on the correct row. Avoid cycling through statuses to discover their meanings.

### Move the same booking

Click **Example-rob** in the yellow row. Even though the day sheet shortened the name, you can see the selected patient and record number in the editor. Check the original **10:00** time and **Office tour** reason.

![Edit an Appointment for Jo at 10:00 with To Do selected and the existing Office tour reason](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-before-move.png)

Change the start time to **10:30**. For this example we also selected **Here** in **Status** to show how a status colour carries over. The two controls work independently. Leave the status alone if you’re just moving the time.

![Start Time changed to 10:30 AM and Here selected in green in the edit window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-change.png)

Click **Update Appt**. Back on the schedule, find the original **10:00** time, then look two slots down. Jo’s row is now at **10:30**. Our clinic uses green for **Here**. Your [status colours](Clinic-configuration) can differ.

![The same day sheet with 10:00 free, Jo in green at 10:30 and the earlier booking unchanged](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-moved.png)

Open **M → Appointment History**. Our 30-minute booking runs from **10:30** through **10:59**. There’s one row for Jo.

![Jo’s Appointment History with a single 10:30 to 10:59 booking, status Here and reason Office tour](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-here.png)

[Compare the two bookings in the printed list](Day-sheet-report#compare-the-schedule-and-the-report)

## Cancel one visit

Open the existing booking and use **Cancel Appt** or the cancellation status defined by the clinic. Review any warning about a billed appointment with the billing team. Verify the saved state using a view that includes cancelled appointments. **Delete Appt** removes a booking and is a different operation. For a series, check the affected dates and review the next occurrence separately.

### What does Cancel Appt leave behind?

In the training example we reopened Jo’s **Office tour**. Look across the buttons at the foot of the editor. **Cancel Appt** is between **Delete Appt** and **No show**. **Exit** leaves the editor.

![Two rows of appointment actions including separate Delete Appt, Cancel Appt, No show and Exit controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-action-row.png)

We chose **Cancel Appt** and reopened **M → Appointment History**. The same time, provider and reason are still on file. **Status** now reads **Cancelled**.

![Jo’s 10:30 entry after cancellation with Cancelled in Status and Comments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-cancelled.png)

[Hide and show the grey row on the schedule](Tip-missing-appointment#try-the-eye-button)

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

## Other ways to use a slot

- [Fill an opening from the waiting list](Demo-opening)
- [What happens when I copy or cut a booking?](Move-or-copy)
- [Book the same person with two providers](Group-appointments)
- [Block a time on the schedule](Block-schedule-time)
- [Follow one appointment between two clinic locations](Demo-sites)

## Four views of one date

Use **Month** to find the day in the month. For a closer look at one provider, select the provider heading in the day view. Look for **All** beside the date to widen the view again.

![A month on the same training calendar](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-appointments-and-schedules-gomonth.png)

![Provider view with All beside the date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-appointments-and-schedules-gozoom.png)

For a comparison across dates, pick the small circle by the provider name. Look for time along the top of **Flip View**. **Day Page** returns to the calendar grid.

![Flip View with dates in rows and time across the columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-appointments-and-schedules-goflip.png)

When you’re back, compare the date, provider and reason text. Here we opened the reasons with the asterisk.

![The day sheet with the reasons visible beside both rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-appointments-and-schedules-deskexpand.png)

[Try the controls one at a time](Schedule-controls).

[Compare the booking provider with the MRP](Demo-provider-columns) · [Check which report filter hid a row](Demo-day-sheet-filter)
