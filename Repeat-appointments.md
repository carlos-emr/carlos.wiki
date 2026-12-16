# Repeat an appointment

[Home](Home) / [Office staff](Office-staff) / [Appointments](Appointments-and-schedules)

**Changing just one day?** [Compare all three dates after editing the middle booking](Demo-repeat-exception).

Suppose there’s already a booking for Tuesday, December 15 at 9 a.m. You’d like to see the same entry on the next three Tuesdays. Start with the booking you’ve already saved.

## Where’s the repeat button?

Open the appointment. Look for the little **R** at the bottom of **Edit an Appointment**, beside **Copy**. If you’ve changed the time, duration or reason, use **Update Appt** and reopen the appointment first. **Create repeats** copies the saved version.

![Edit an Appointment with the R control on the bottom row near Cut and Copy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/plain-visit.png)

*The R opens Repeat Booking. The neighbouring Copy control is for copying a booking.*

## Repeat it every week

1. Click **R**. Under **How often?**, leave **Every** at **1** and select **Week**. For alternate weeks choose **2** and **Week**.
2. Open the calendar beside **End on**. Pick January 5, 2027. The field displays **05/01/2027** in day/month/year order.
3. Select **Create repeats**. The result gives the number of new bookings.

![Repeat Booking with Every 1 Week and an end date of 05/01/2027](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/repeat-setup.png)

*CARLOS includes the end date when it falls on the repeat interval. The screen allows up to 366 appointments and a period of up to ten years.*

![Confirmation that three appointments were created](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/repeat-result.png)

*Three is correct. December 15 was already on the schedule.*

## Where did the copies go?

Choose **Close**, then open **Master Record → Appointment History**. The list in this example runs from newest to oldest. You can see January 5, December 29, December 22 and the original December 15 booking. All four run from 09:00 through 09:29.

![Appointment History showing four Tuesdays with the same start time, duration and reason](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/repeats-saved.png)

*Click a date in the first column to open that appointment.*

## What do the other buttons change?

| Control | Effect |
| --- | --- |
| **Update Appt** on the ordinary edit screen | Changes the open booking. |
| **Create repeats** | Adds copies on the dates calculated from the interval and end date. |
| **Recurring Update** | Applies changes to existing appointments that match the repeat criteria. |
| **Recurring Cancel** | Cancels matching appointments when the action is available. |
| **Recurring Delete** | Deletes matching appointments. This is a separate action from cancellation. |

If the result window closes before you read it, **Appointment History** is the quickest way to see which dates already exist. **Show Deleted** includes entries that the regular list leaves out.

[Find an opening](Find-an-open-appointment) · [Change one booking](Appointments-and-schedules#change-the-time-or-record-arrival)
