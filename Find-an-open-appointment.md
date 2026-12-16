# Find the next opening on a schedule

[Home](Home) / [Office staff](Office-staff) / [Appointments](Appointments-and-schedules)

There are two **Search** controls on the day sheet. The word **Search** beside **Schedule** at the top finds a person. The little **S** beside **W** in a provider’s column finds a time. If you’re looking at a box that asks for a surname, you’ve opened the first one.

![Close-up of W, S, the view selector, provider name and asterisk on the schedule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/day-controls.png)

*W opens the week. S searches for an opening. The asterisk shows or hides the reason beside a booking.*

## Find three openings

1. Open **Schedule**. Find the provider’s column. Hover over **S** beside **W** to see **Search**.
2. Select it to open **Search for Next Available Appointment**. The provider is filled in. You can change the selection here.
3. Choose **Day of Week**, a start and end under **Time of Day**, and **Appointment type**. **Any** keeps the type filter open. Set **Number of results** to **3** and select **Submit**.

![Search for Next Available Appointment with provider, weekday, time range, appointment type and result limit](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/slot-start.png)

*The number at the bottom controls how many openings CARLOS returns. It doesn’t set the length of the appointment.*

![Three available slots for the same provider at 09:00, 09:15 and 09:30 on December 16](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/three-slots.png)

*Here all three openings are on the same morning. Each line is a possible start time.*

## Open a time

Select a row. **Make an Appointment** opens with that date, time and doctor. In the example, selecting **09:00** on December 16 opens a 15-minute slot. The patient field is still empty.

![Make an Appointment opened from the first search result with date and time filled in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/slot-open.png)

*You can still change the duration here. Selecting a result hasn’t booked the slot.*

Use the **Patient** field to [finish the booking](Appointments-and-schedules#make-a-booking). The saved appointment appears on that provider’s schedule for the date in the editor.

## Want more than one day on screen?

Click **W** for **Week view** in the provider’s column. The headings across the top now show days of the week. The provider’s name appears above them.

![Week 51 for one provider with seven day columns and a Tuesday appointment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/week.png)

*An easy way to tell which view you’re in is to read the column headings. This view has dates across the top.*

For a particular day, click the date on the day sheet. Pick the month in the calendar, then the day. **Today** takes you back to the current date.

![Schedule date picker with month names, navigation arrows and the selected day](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/calendar.png)

*The blue circle marks the selected date.*

## Why do I get so few results?

| What you see | Where to look |
| --- | --- |
| Three openings, all on one day | Increase **Number of results**. The list counts slots. |
| A different provider’s name | Check the **Provider** selector at the top of the search. |
| Nothing for a particular type | Try the same range with **Any**. The [schedule template and codes](Clinic-configuration) affect what appears. |
| The opening has gone | Run the search again. The result list describes availability when you ran it. |

[Repeat an appointment](Repeat-appointments) · [Day sheet report](Day-sheet-report) · [Personal schedule settings](Signing-in-and-navigation#change-a-personal-preference)

## If there is a waiting list

- [Keep an appointment waiting list](Appointment-waiting-list)
- [Fill an opening from the waiting list](Demo-opening)

## Why has the first suggestion changed?

In this separate practice run, **09:00** was the first opening. After the test added a booking there, the same range began at **09:15**.

![First search showing 09:00 and then 09:15](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-find-an-open-appointment-qappt08.png)

![Next search with 09:15 as the first result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-find-an-open-appointment-qappt09.png)

Search again if you’ve had the results open for a while. If you’re trying to confirm the previous booking, check the person’s **Appointment History** instead. [Follow an entry from the history row](Demo-cancelled-row).
