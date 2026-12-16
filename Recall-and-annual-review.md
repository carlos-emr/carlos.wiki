# Where do the stop signs on the schedule come from?

[Home](Home) / [Appointments](Appointments-and-schedules) / [Preventions](Preventive-care-and-measurements)

See a little red stop sign beside an appointment? CARLOS can display prevention reminders on the day sheet. The clinic can turn the display on or off, and can change the individual items shown.

![Booked 09:00 row with E, B, M, Rx and P beside the name](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-day-row-letters.png)

Point to the name to open the appointment details. The example shows the time, the reason and several lines below it. The reminder text appears beside a bell in this view.

![Day sheet with the dark detail panel open beside the 09:00 booking](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-hover-panel.png)

## Find the display switches

![Schedule Management menu with Prevention Notification Settings below the group controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-admin-schedule-menu.png)

Open **Administration → Schedule Management** and look for the prevention notification settings. **Display on Appointment Screen** is the main switch. The list under **Customize Prevention Notification Settings** has a separate choice on each row.

![Display on Appointment Screen set to Enabled with a Save button beneath it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-notification-main-switch.png)

![Appointment Prevention Notification Settings with a main switch and individual enabled and disabled choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/notify-admin.png)

*The top switch has a Save button. Further down, Save Custom belongs to the individual choices.*

![Bottom of the individual notification choices with Save Custom below the rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-notifications-save-custom.png)

These settings change what you see on the schedule. To see the dates and statuses on file, open [Preventions](Preventive-care-and-measurements) in the eChart. **Set next date** there belongs to a single entry. The [provider preferences](Personal-preferences) also have a **Lab, Prevention & Messaging** section.

## Run the Ontario Prevention Report

From the schedule open **Report → Ontario Prevention Report**. Choose the saved **Patient Demographic Query**, the **Prevention** and the **As of** date. Click **Run Report**.

![Prevention Reporting with Patient Demographic Query, Prevention, As of and Run Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/recall-report.png)

*The saved query defines which records are in the search. As of sets the date for this run.*

Here’s the same report with a training query selected. Look for the name you saved in [Demographic Report Tool](Reporting-and-data-quality). Check the **As of** date each time you reopen the report.

![Prevention Reporting with Local Test - Basic Demographics selected and the As of date visible](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-prevention-report-query.png)

If two runs differ, compare the query name and the date. A chart can also have a manually selected reminder date. [See how to save a demographic query](Reporting-and-data-quality).

## Why does an annual review look shorter when I reopen it?

A new plan offers the full risk list. A saved plan narrows the sections to the selected risks, applicable age and sex groups and items recorded as done or not applicable. Reopening a saved plan can therefore show fewer sections than opening a new one.

After an upgrade, the [planner configuration and backups](Upgrades-and-migration#preserve-clinic-settings-and-the-chart) guide identifies the files that control the lists.

[Measurement history](Measurement-history) · [Clinic settings](Clinic-configuration) · [Reports](Reporting-and-data-quality)
