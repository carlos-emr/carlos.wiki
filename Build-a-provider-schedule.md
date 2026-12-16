# Set up a provider’s first week

[Schedule settings](Clinic-configuration) / [Day sheet](Appointments-and-schedules)

You’ve added a provider and can see their name in the menu, but the column has no hours. There are three places to look. A **code** describes a block of time. A **day template** puts those blocks on a grid. A **schedule period** tells CARLOS which dates should use that grid.

Use a fictional provider with an empty calendar to try the example. **Next** in the week window writes dates to the schedule.

![The provider selector above Holiday Setting and Template Code Setting](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-provider-selector-above-holiday-setting-and-template.png)

## Start with a code

Open **Administration → Schedule Management → Schedule Setting**. Choose **Template Code Setting**. Look at the existing letters, descriptions, colours and durations. Pick one you’ll recognize on the day sheet. A status colour for an appointment comes from [Appointment Status Setting](Clinic-configuration).

![Code, description, duration, colour and booking limit in Template Code Setting](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-code-description-duration-colour-and-booking-limit-in.png)

## Make a morning grid

At the bottom of **Schedule Setting**, choose the name beside **Template Setting**, then click the **Template Setting** link. The upper provider selector opens a different window. Give it a short name and a description. In our example the grid uses 15-minute cells. Set the cells beginning at 9:00, 9:15, 9:30 and 9:45 to the same code. Here we used **OfficeAM** for the name and `1` for the 15-minute code. That’s four cells for one hour. **Save** stores the template.

![Training provider selected in the lower Template Setting list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-training-provider-selected-in-the-lower-template-setting.png)

Reopen it using **Edit** in the picker. Check where the colour begins and ends. Saving the drawing gives you a reusable day. It still needs dates.

![OfficeAM with four cells marked 1 on the morning grid](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-officeam-with-four-cells-marked-1-on-the.png)

![Saved OfficeAM reopened from the list above the grid](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-saved-officeam-reopened-from-the-list-above-the.png)

## Put the day on the calendar

Return to **Schedule Setting** and select the provider to open the week window. Choose the start and end of the period. For a single week, check both dates are in that week. Pick **OfficeAM** in the list on the right. Tick **Tue** and click the **<<** button beside Tuesday to copy the name into the row. Repeat for Wednesday. Check both names before continuing. Our training period runs from 21 to 25 December.

![OfficeAM assigned to Tuesday and Wednesday for a five-day period](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-officeam-assigned-to-tuesday-and-wednesday-for-a.png)

*The **«** buttons copy the selected template name into the weekday rows.*

Click **Next**. CARLOS creates the schedule dates and shows the calendar. Read the **effective** dates above the grid. The displayed month can be different from the start month. Use **last month** or **next month** and check the full date in the small window when you click the day. **Next** from the calendar takes you to the finish screen.

![Calendar showing OfficeAM on the Tuesday and Wednesday columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-calendar-showing-officeam-on-the-tuesday-and-wednesday.png)

*Read the effective dates above the calendar as well as the month being displayed.*

![Completed schedule with the choices to start again or finish](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-completed-schedule-with-the-choices-to-start-again.png)

## Find the result

Open **Schedule** on the chosen date. Find the provider and look for the code in the four time slots. Check the first slot after that block too. Use **W** for the week and **S** to [look for an opening](Find-an-open-appointment).

For an exception to this pattern, [open a date in the calendar](Schedule-exceptions).

![Wednesday day sheet with just the morning block available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-wednesday-day-sheet-with-just-the-morning-block.png)

![Code 1 from 09:00 through 09:45 and no code at 10:00](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-code-1-from-09-00-through-09-45.png)

## What staff see when booking

- [Change an appointment status label or colour](Appointment-status-colours)
- [Set the defaults for a booking type](Appointment-type-defaults)
- [Which clinic is this window using?](Site-filters)
