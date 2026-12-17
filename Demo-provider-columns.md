# Whose name is on this booking?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Try this without saving.** [Sign in](Your-first-day#sign-in) to the practice clinic. Pick a fictional record that already has a booking in its history. We used Jo, number 3017. Keep that number handy.

## Start with the appointment

Open **Search**, choose **Demographic No**, enter your practice number and open the result. Select **Appointment History** at the upper left.

![Appointment History directly above Billing on Jo’s Master Record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whonav.png)

Read across the row for 22 December. **Provider** reads **carlosdoc,doctor**. The row is still visible here with a status of **Cancelled**.

![One cancelled appointment at 10:30 under the provider column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whohistory.png)

Follow the date. Look at the name in the **Edit an Appointment** heading and the start time. Close this window without updating the booking.

![Booking editor for the same provider, date and time](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whoslot.png)

## Now read the record

Return to the same Master Record. Choose **Edit**. Scroll down to **Internal Providers**.

![Top of the Ontario Master Record editor with the demographic fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-ontedit.png)

On Jo’s record **MRP** is empty. You can still see whose schedule the appointment was on.

![Empty MRP selector next to the other provider fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whomrp.png)

Below that, **Enrolled To** has its own selector in **Clinic Status**. On this example it is empty too.

![Enrolled To and Enrolment Status in the Clinic Status section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whoenrolled.png)

One line farther down, **Patient Status** reads **AC - Active**. You can see all three states on a single record.

![Active in Patient Status below the empty Enrolled To field](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whoactive.png)

## Check what was actually saved

On the disposable copy we picked a name in **MRP** and stopped before saving.

![A name temporarily selected in MRP](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whounsaved.png)

We closed the editor and opened the same record afresh. The name had disappeared. If you are following along in a working clinic, leave the selectors alone.

![Empty MRP when the same record is opened again](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whoreopen.png)

| Your question | Look here |
|---|---|
| Which provider was on a particular booking? | Appointment History → Provider, on that date and time |
| Which records will the provider list include? | Check its selection rule and the saved MRP. [See the provider list example](Report-provider-list). |
| Who is shown under Enrolled To? | Clinic Status → Enrolled To |
| Is this record marked active? | Clinic Status → Patient Status |

Close the extra windows and [log out](Your-first-day#log-out).

[Why is my Billing link called something else?](Clinic-screen-differences) · [Count charts by assigned provider](Report-provider-list) · [Why did the day sheet go from four to two?](Demo-booking-history)
