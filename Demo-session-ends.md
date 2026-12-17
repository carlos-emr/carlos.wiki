# The schedule returned to Sign in. What about my other windows?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**[Sign in](Your-first-day#sign-in) to a [practice clinic](Practice-setup).** Start with a saved practice appointment you can recognize. These pictures use fictional records on the Ontario beta 11 candidate.

## Find something you can check again

Choose **Search** on the schedule. Our training surname is **Example-Robin**. We’re looking for **Jo**, number **3017**.

![One match for Example-Robin with Jo’s number in the first column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitlist.png)

Open the Master Record and choose **Appointment History** on the left. Leave the schedule available in its own window.

![Master Record 3017 with Appointment History at the top of the left menu](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitrecord.png)

We picked the **Office tour** row for December 22. It ran from **10:30** to **10:59** and the status was **Cancelled**. This is an existing entry. There’s nothing to edit.

![One Office tour row with Cancelled in the status column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exithistory.png)

## When you choose Log Out

At a shared computer, finish your saves and close patient windows first. Choose the power symbol labelled **Log Out** on the schedule. Confirm that the sign-in page has returned and check for any other open windows or downloads.

![The day sheet and the power button at the upper right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitschedule.png)

For this test only we left the fictional search and record windows open. Search closed, the record window showing Appointment History closed and the schedule returned to **Sign in**. A separate PDF viewer, downloaded file or another browser can remain open. Check before leaving.

![Empty sign-in fields after Log Out](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitresult1.png)

## What if I just stop working?

An open schedule doesn’t tell you when the session will end. On a shared computer, use **Log Out** when you finish and lock the workstation when you step away.

We left the schedule, Search and Appointment History open without touching the keyboard or mouse. On this isolated training installation the operator had set the inactivity limit to five minutes. After five minutes and 21 seconds we refreshed the schedule. At the next check all three windows were still open.

![The refreshed day sheet with the provider name and Log Out still visible](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-timedresult1.png)

We didn’t see an automatic sign-out in this exercise. The picture shows the refreshed schedule. It can’t tell you which background activity the server counted. If this differs from your site’s policy, tell the administrator which windows were open and what happened when you returned.

## When the server ends the session

A window that still shows a name can be out of date. If you were editing, stop before using Save or Submit again. Follow the [recovery steps for a returned sign-in screen](Tip-sign-in-returned). Keep unfinished text inside the approved workspace.

Here we left three windows open on an isolated copy while an operator restarted CARLOS. The record was still visible during the interruption.

![The practice record that was open before the service interruption](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-pauserecord.png)

When the browser recognized the expired session, Search and the Master Record closed. The schedule returned here. This happened after a service restart. The idle-window exercise above had a different result.

![Sign in after the service returned and the two other windows closed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-pauseend0.png)

## Check the last saved item

Check the server address and sign back in with your own account. Confirm your name and the provider column. Start again from **Search** so you know which record you’re reading.

![The schedule after a new sign-in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitback.png)

We checked the same booking after logout and after the idle test. Each time we signed in again and reopened **3017 → Appointment History**. The name, date, times, status and reason all agreed with the original row. Your own check might be a [saved form](Demo-receipt-check) or [a registration](Demo-repeat-save). If the result is uncertain, ask the clinic’s support contact to check the original action before repeating it.

![The 10:30 cancelled row after a fresh login, identical in both exercises](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-exitcompare.png)

[Return to the schedule](Tip-back-to-schedule) · [Log out](Your-first-day#log-out) · [Choose another demo](Guided-demos)
