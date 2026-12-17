# Print a day sheet

[Home](Home) / [Office staff](Office-staff) / [Reports](Reporting-and-data-quality)

Want a list of appointments without all the empty time slots? Open **Report** at the top of the schedule. **Day Sheet** is the first item in the list.

## Choose what goes on the page

1. Select a provider or a group in the **Day Sheet** row. Groups have **GRP** in front of the name.
2. Choose the **From** and **To** dates. Set them to the same date for one day. The time selectors on the right limit the hours.
3. Select **All appointments** to open the report. **Non Rostered Only** narrows the selection.

![Report List showing the Day Sheet provider, date and hour selectors and the All appointments link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/day-report.png)

*All appointments is a link. You don’t have to hunt for a Run button at the bottom of this page.*

## Read the report

The heading gives the provider, date and hours. The columns include the appointment time, patient, chart number, enrolment, booking status and comments. **Show Only Self Booked** is a separate filter on the report itself.

![Day Sheet report showing one 09:00 appointment with Print, Exit and Show Only Self Booked](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/report-day.png)

*The time beside Print is when the report was generated. The appointment time is in the first column.*

Choose **Print** to open the browser’s print dialog. **Exit** closes the report. If the schedule has changed since you opened this list, run the report again to get the new rows.

## Compare the schedule and the report

Remember [Jo’s Office tour](Appointments-and-schedules#move-the-same-booking)? We ran the list after moving it to **10:30**. We used **22 December** in both date fields, chose **9 am** through **12 pm** and clicked **All appointments**.

![Report List with both dates set to 22 December and the morning hours selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-sheet-one-morning.png)

The date near **Print** is the day we ran the report. The line **under** the controls is the date we asked for. Look in **Comments** for **Office tour**.

![Day Sheet for December 22 from 9 to 12 with Follow-up at 09:00 and Office tour at 10:30](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-sheet-two-visits.png)

Here’s the same list with the browser’s print styling. The controls have gone. The provider, hours and two appointment rows remain.

![Print layout of the morning list without Print, Exit or the self-booked filter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-sheet-print-layout.png)

### Why did the report go blank?

We checked **Show Only Self Booked** and the list was empty, even before we cancelled Jo’s appointment. Clear the checkbox before changing the dates.

![Show Only Self Booked selected and column headings with no appointment rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-sheet-self-booked.png)

After cancelling Jo’s booking we ran **All appointments** again for the same morning. Only the 09:00 row appeared. To see the cancellation itself, open [Appointment History](Tip-missing-appointment).

![Fresh report after the cancellation showing only the earlier 09:00 row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-sheet-rerun.png)

[Find an open appointment](Find-an-open-appointment) · [Search by patient](Patient-registration) · [More reports](Reporting-and-data-quality)

[Try the self-booked filter in both directions](Demo-day-sheet-filter). Watch the 09:00 row reappear.
