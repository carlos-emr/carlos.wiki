# Why did the day sheet go from four to two?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Scheduler access and four fictional appointments on one practice day.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Schedule** on that day. Write down each start time.

The two rows are still on the screen. Why did the number beside the provider change? Follow **09:00** and **10:00** on one practice schedule.

**Start on Schedule** with an account that can edit bookings and see Appointment History. We used the Ontario beta 11 candidate. The names beginning with FAKE are generated for the exercise. Two other bookings are already marked Billed. Leave those alone.

## Read the starting count

Open the day and check the name above the column. The number in parentheses is **4**. Write down the date and the start times. In this example one person has all four appointments.

![Four coloured bookings in one provider column with the count beside the provider](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkstart.png)

Open **M → Appointment History** on the same record. The two earlier rows say **To Do**. The two later ones say **Billed**. Close the history window.

![Appointment History before the changes with the two To Do times and two Billed times](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkhiststart.png)

## Try No show on the first booking

Click the **09:00** booking. Check **Start Time** before looking at the buttons along the bottom. **No show** is a separate action from the Status list.

![The 09:00 edit window with the current status and the No show button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkn.png)

Click **No show** once. The edit window closes and CARLOS reloads the day. The first row changes appearance and the count drops to **3**.

![The day sheet after the first change with three still counted](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bksheetn.png)

Click the same appointment again. Read **Status**. It says **No Show**. Close the window without another change.

![The reopened 09:00 appointment showing its saved No Show status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkaftern.png)

## Try Cancel Appt on the second booking

Open **10:00**. This time choose **Cancel Appt**. CARLOS keeps the row and its time.

![The 10:00 appointment before choosing Cancel Appt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkc.png)

![Both earlier rows shaded on the day sheet and a count of two](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bksheetc.png)

Reopen **10:00**. Look for **Cancelled**. Both rows can look much the same on the grid. The text tells them apart.

![Cancelled selected on the reopened 10:00 booking](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkafterc.png)

## Check both from one window

From the Master Record choose **Appointment History** again. If you left the old history open, close and reopen it first.

![Appointment History in the Master Record links for the practice chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkchart.png)

![Four retained appointments with No Show at 09:00 and Cancelled at 10:00](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkhistend.png)

| Time | History now shows | Included in this day sheet count? |
| --- | --- | --- |
| 09:00 | No Show | No |
| 10:00 | Cancelled | No |
| 11:00 and 12:00 | Billed | Yes, both |

**A different count?** Check the provider column, date, group and site before repeating an edit. Compare the time in History with the time in the popup. A billed booking can add a confirmation window. In a separate check, dismissing it left the appointment unchanged.

[Book, move and cancel appointments](Appointments-and-schedules) · [Where did my appointment go?](Tip-missing-appointment) · [Did CARLOS keep the last change?](Demo-save-check)

## Check the result and finish

Return to that provider and date. Compare the displayed count with each status in **Appointment History**.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
