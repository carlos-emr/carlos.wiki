# Change one day, leave the rest of the week alone

[Build a provider schedule](Build-a-provider-schedule) / [Appointments](Appointments-and-schedules)

Suppose your training calendar shows a morning grid on Tuesday and Wednesday. You want to try an afternoon grid just on Tuesday. Open the calendar for that provider. Changing the shared template could affect other dates.

![Separate OfficePM grid with the 14:00 block filled in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-separate-officepm-grid-with-the-14-00-block.png)

## Put a different template on one date

1. In **Administration → Schedule Management → Schedule Setting**, select the provider. Open the calendar for the relevant period.
2. Click Tuesday’s date. Read the full date at the top. Here we picked **2026-12-22** in a period running from 21 to 25 December.
3. Leave **Available** set to **Yes**, choose **OfficePM** in **Template** and click **Save**. Check the template name in the calendar.
4. Go to the day sheet on Tuesday, then Wednesday. The two columns should now use different hours. Existing appointment rows have their own [move and cancel controls](Appointments-and-schedules).

![Tuesday 22 December with its original OfficeAM template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-tuesday-22-december-with-its-original-officeam-template.png)

![OfficePM selected in the same one-day window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-officepm-selected-in-the-same-one-day-window.png)

For a block in the middle of the day, make a separate day template with the relevant cells left out of the bookable grid. Apply it to the one date and check the result with **S**. A descriptive colour alone doesn’t tell you whether a slot will appear in the search.

The afternoon template in our example uses four 15-minute cells starting at 14:00. Tuesday now has that block. The Wednesday column still shows the morning block. The assignment on the calendar changed, and both template definitions are still available.

![Tuesday highlighted with the afternoon template and Wednesday still showing OfficeAM](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-tuesday-highlighted-with-the-afternoon-template-and-wednesday.png)

![Code 1 at 14:00, 14:15, 14:30 and 14:45 on Tuesday](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-code-1-at-14-00-14-15-14.png)

## Put a name on a holiday

In **Schedule Setting**, open **Holiday Setting**. Navigate to the year and month, tick the date, enter the holiday name and click **Save**. The name appears beside the date. Reopen the month to see the saved entry. Check the provider’s day sheet separately to see what’s available for booking.

![Holiday name above the month with one date ticked](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-holiday-name-above-the-month-with-one-date.png)

## What does Delete beside the period do?

The period list in the week window works on a range of dates. Confirming **Delete** marks the selected period and its schedule dates as deleted. If you’re looking at a whole range when you meant to change one afternoon, cancel the confirmation and return to the date in the calendar.

![The period selector and Delete above the start and end dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-period-selector-and-delete-above-the-start.png)

[Appointment types and colours](Clinic-configuration) · [Find a hidden booking](Tip-missing-appointment)
