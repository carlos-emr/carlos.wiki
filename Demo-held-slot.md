# Why did Add Appointment disappear?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**[Sign in](Your-first-day#sign-in) to a [practice clinic](Practice-setup).** Use two practice bookers and a schedule they can both open. These pictures use fictional records on the Ontario beta 11 candidate.

Two people have opened the same time. Both can see **(locked)**, but only one has **Add Appointment**. Check the buttons as well as the viewer count.

## Start with the ordinary window

From the day sheet, choose a free time. With temporary locking turned off, our practice window had **Add Appointment** and no viewer count. The setting is **appointment_locking_timeout**, which defaults to zero.

![Ordinary Make an Appointment window without a viewer notice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-nohold.png)

## Look at the same time from two desks

On a separate run with locking enabled, the first desk opened 09:00. There’s one viewer. The first desk still has the buttons.

![First desk with Viewers 1, locked and Add Appointment available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lock04.png)

From a second login open the same provider, date and overlapping time. Now there are two viewers. The booking controls have disappeared from the second desk. The search control is beside the patient field. It can be temporarily unavailable during the check.

![Second desk with Viewers 2 and no Add Appointment or Group Appt buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lock09.png)

Changing the duration to 30 minutes triggered another check. The time still overlapped. Search became available again, while the booking controls stayed hidden.

![Thirty-minute duration in the overlapping window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lock10.png)

Compare a different free time. Here the second booker opened **16:30**. The booking buttons returned. We left the schedule unchanged.

![The same booker at a different free time with booking buttons available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lock12.png)

## When the first person leaves

We returned the second booker to 09:00. The first window was still open.

![The original time unavailable while both windows are open](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lockoccupied.png)

The first person closed their window without booking. In our run the second window had its buttons back when we checked 17 seconds later. We refreshed to confirm. The notice still said **(locked)** because the remaining viewer held the slot.

![The same time after refresh with one viewer and Add Appointment back](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lockreleased.png)

The wait depends on the installation and how the first window closed. If an abandoned hold has to expire, give it time, then reopen the day sheet. Check for a new appointment before booking. A [block deliberately entered on the schedule](Demo-time-block) is a separate item. Closing a booking window won’t remove it.

[Return to the schedule](Tip-back-to-schedule) · [Log out](Your-first-day#log-out) · [Choose another demo](Guided-demos)
