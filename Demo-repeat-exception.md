# Does an edit change the whole series?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · An empty provider column, one fictional person and schedule editing access.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Choose **Schedule** and mark three free dates.

Three dates, one note to change. We made this booking in the practice clinic to see what happens when someone opens just the February appointment from **Schedule**.

## Start near the end of a month

Use a spare provider column and a fictional patient. Here we started at **08:00 on January 30, 2028**. The short text in **Notes** makes our three bookings easy to recognize later.

![New appointment with the original Notes text at the bottom of the window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-serstart.png)

Open **Repeat**. We chose a monthly interval of one and ended on March 30. The red message in this picture came from trying an earlier end date first. The box now contains the corrected date.

![Monthly repeat options with the corrected March end date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-serchoices.png)

Read the count before closing the window. CARLOS reported **three**. The January slot is one of them. A second click to add January separately would be a mistake.

![Confirmation showing three appointments created](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sermade.png)

## Change the middle booking

Open February 29 on the day sheet. The monthly booking fitted the last day of February in this leap year. Check both the date in the heading and the provider column.

![Tuesday February 29 with the booking in the first time slot](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-serdaybefore.png)

Open that booking. Read **Notes** near the bottom, below the appointment details.

![February appointment with the original text in Notes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sereditbefore.png)

Change just that box. We entered `Desk review - February only` and used **Update** in this appointment window.

![February edit before Update with the replacement in Notes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sernewtext.png)

## Compare the neighbours

We opened each date again from the schedule. On a busy day the blocks can look identical. The difference is inside the editor.

| Date in 2028 | Time on reload | What we found in Notes |
|---|---|---|
| January 30 | 08:00 | Original text |
| February 29 | 08:00 | Desk review - February only |
| March 30 | 08:00 | Original text |

![January appointment after the February edit with its original note](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sereditafter0.png)

![February appointment reopened with the desk review text still present](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sereditafter1.png)

![March day sheet with the booking back on the 30th](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-serdayafter2.png)

![March appointment still carrying the original note](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sereditafter2.png)

The stored list also contained exactly three bookings. Only the middle note changed. This check covers **Update** on an individual booking. For a second view of the dates, open the same patient's [Appointment History](Demo-booking-history). Check the date range there before looking for a missing day.

[Repeat an appointment](Repeat-appointments) · [Why did the day sheet go from four to two?](Demo-booking-history) · [Change one day, leave the rest of the week alone](Schedule-exceptions)

## Check the result and finish

Reopen all three dates and compare the middle entry with both neighbours. The series remains in the practice calendar.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
