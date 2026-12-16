# I closed the window after Cut. Where did my booking go?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Schedule editing access, a practice booking and two possible destinations.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** On **Schedule**, check the original time before using Cut.

**Cut takes the booking off the schedule immediately.** Closing the next window doesn’t put it back. Here’s what happened to a fictional 09:00 booking in the Ontario beta 11 training clinic. We left the original browser session open.

## The first slot

We started with four bookings. Watch the 09:00 row and the number in parentheses beside the provider’s name.

![Four bookings on the day sheet before moving the 09:00 entry](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut08.png)

The editor shows **09:00**, **15 minutes**, and **Daysheet Printed**. The scissors at the bottom are **Cut**. If you want a second appointment while leaving this one in place, see [Copy](Move-or-copy) first.

![The original appointment with Cut and Copy at the bottom of the editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut09.png)

We clicked **Cut**. The number went down to three. CARLOS archived that booking. We checked the archive as part of this exercise. No new slot had been saved yet.

![Three bookings and an empty 09:00 row immediately after Cut](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut10.png)

## The window we closed

The first opening we chose was 14:00. CARLOS filled the editor, but we closed that window without adding the appointment. When we tried 14:15, the patient didn’t fill in a second time.

![New booking window at 14:15 with the Paste button below the fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut12.png)

In the same session **Paste** brought back the copied details. We closed this second practice window as well. The day sheet still had three appointments. Neither 14:00 nor 14:15 had been booked.

![Schedule with the first two afternoon slots still empty after closing the editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut13.png)

## A saved destination

We tried 14:30. Look at the **Start Time** before clicking **Paste**. Verify the name and chart, provider, time and status in the destination window before saving. The old status and the new one can differ.

![Add appointment at 14:30 before pasting the retained information](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut14.png)

We deliberately typed an impossible duration in our test copy. **To Do** is selected here. The previous appointment said **Daysheet Printed**.

![Pasted patient and notes with an intentionally invalid duration in the test editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut15.png)

**Add Appointment** refused that duration. The message asks for a start time and duration within one day. No new booking was stored.

![Same-day warning in the destination window with the duration corrected to 15 minutes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut16.png)

After we changed the duration to 15 and clicked **Add Appointment**, 14:30 appeared on the day sheet. The total returned to four. The test found one new row and the one archived original.

![One 14:30 booking on the day sheet with the total back at four](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-cut-recovery-cut17.png)

**Already signed out?** In a separate training check, a new session did not offer the old Paste action. Check the intended provider, date, both slots and [Appointment History](Demo-booking-history) first. If the stored result is unclear, ask the person who manages the schedule to reconcile it before you make another booking.

[What happens when I copy or cut a booking?](Move-or-copy) · [Why did the day sheet go from four to two?](Demo-booking-history) · [Book, move and cancel appointments](Appointments-and-schedules)

## Check the result and finish

Return to the source and destination dates. Locate the one saved booking in history before moving anything else.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
