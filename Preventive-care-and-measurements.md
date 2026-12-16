# Find Measurements and Preventions in the eChart

[Home](Home) / [Clinical staff](Clinical-staff) / [Patient chart](Patient-chart-and-encounters)

Looking for the last value entered in Vitals? Open **Measurements**. For a timeline of events, status labels and reminder dates, open **Preventions**. Both have a shortcut in the eChart.

## Enter a group of measurements

1. Click **+** beside **Measurements** in the eChart. Open **Input Groups → Vitals**, or another group configured at your clinic.
2. Each row has a measuring instruction, a value field, an observation date and a comment box.
3. **Submit** saves the measurement and can insert text into an open encounter. That editor has its own Save button.
4. Open the group again. Click the clock to the right of **Last value** to see the history.

[Follow a sample value from the input box to the history table](Measurement-history). The clinic administrator can change the groups under [Customize Measurements](Measurement-groups).

![Vitals rows showing measurement type, instructions, value, observation date and comments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/vitals.png)

*The units appear alongside each field. Your clinic’s groups may have different rows.*

## Read the Preventions screen

The left side lists event types. The timeline shows dates already on file. Click the event type to open its entry window, or open an existing date to see the saved details.

The fields vary by type and status. An immunization entry can have **Pick vaccine brand/generic**, lot and site fields. **Completed externally** can display an outside provider. **Set next date** opens the individual reminder options.

![Preventions view with a list of event types beside a patient timeline and reminder flags](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prevention.png)

*Find the type at the left, then read across to see the dated entries and flags.*

![Prevention entry with Completed, Completed externally, Refused and Ineligible choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/add-prevention.png)

*The status choices are at the top of the entry window.*

<details>
<summary>Show the fields under Set next date</summary>

![Expanded Set next date area with Next date and Never remind options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/next-prevention.png)

*Next date takes a date. Never remind suppresses future reminders for this item.*

</details>

## A registry submission is uncertain

If the Ontario registry workflow explicitly reports that nothing was sent, resolve the ONE ID sign-in and review the same submission again. If the submission is **pending** after a timeout or gateway error, ask the responsible team to reconcile with the registry. Beta 11 has no screen to resolve this uncertain state. Avoid creating a duplicate event or attempting another submission.

[Reminder settings](Recall-and-annual-review) · [Reporting](Reporting-and-data-quality) · [Charts and notes](Patient-chart-and-encounters)

## Customize the display

- [Add two cards to a personal Health Tracker and take one away](Demo-tracker)
- [Read a flowsheet and preview a selection](Health-Tracker)
- [Set up a flowsheet and see who gets each row](Flowsheet-settings)
