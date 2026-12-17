# A staff change on the schedule. What else changed?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Administrator access, two spare providers and fictional linked items.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Administration → User Management** in a resettable practice copy. Follow the pictures on any shared installation.

The name on a master record, the column holding an appointment and the person assigned a tickler are three different places to look. We used separate practice examples to make each one visible. None of these screens alone can confirm a complete staff transfer.

## Identify the record first

Open **Administration → User Management**. A provider record, a sign-in and a role have separate entries. Use [provider search](Accounts-roles-and-access) to check the provider number, especially where surnames repeat.

![Administration Panel with provider, login and role entries in User Management](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-usernow.png)

## What did Update Patient Provider change?

In the **Data Management** area, open **Update Patient Provider**. Read the heading of the section you're using. The **Most Responsible Provider (MRP)** and **Resident** sections have their own controls.

![Provider update page with separate replacement sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-staff03.png)

Our test library contained three records in one fictional surname range. A range excluding all three returned **0**. We checked the list and range before doing anything else. A zero can be the right answer.

![First replacement showing the zero-record result on the form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-staff12.png)

We then tested the matching range on these fabricated records. The result was **3 record(s) have been updated**. The stored MRP changed on exactly those three. A reverse update restored the original association in the training copy.

![Three records reported changed by the MRP section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-staff14.png)

The separate Resident exercise reported two updates. It changed resident entries. This is why a number at the top of the page needs the name of the action beside it in your notes.

![Two updates reported after the separate Resident check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-staff17.png)

## Check a future booking independently

Open a known future date, look at the provider heading and open the actual appointment. Compare its date, time and provider with the entry in **Appointment History**. This picture is from our [three-date schedule check](Demo-repeat-exception).

![March 30 booking in its own schedule column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-serdayafter2.png)

![Same future booking with its date and provider in the appointment editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-repeat-exception-sereditafter2.png)

The provider update test counted demographic changes. It did not establish a move of future bookings. Always check the destination day as well if a schedule change was expected.

## Look for an existing assignment

In the next practice check we opened an active tickler with an inactive assignee. The editor kept the selected name and added **(Inactive)**.

![Inactive provider still selected in the Edit Tickler window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-sttask07.png)

Changing only **Priority** and saving kept that assignee. Look at **Assigned To** after reopening to confirm who still has the task.

![Changed priority with the inactive name still selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-sttask08.png)

[Compare a role change, login expiry and an inactive assignee in pictures](Demo-staff-handover).

## What can the administrator confirm?

In **System Reports**, use the log report for the relevant provider and date range. Our test compared the login rows for one provider and then all providers with the corresponding activity records.

![Provider and period controls in the log report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-audit09.png)

![One provider's dated activity report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-staff-change-audit16.png)

A login entry can confirm a recorded event. It can't tell you where tomorrow's appointment is booked. For a handover, record the answers separately for **login access**, **provider association**, **future schedule** and **open assignments**.

[Set up, change or close a staff account](Accounts-roles-and-access) · [Where did my tickler go when I switched clinics?](Demo-two-sites) · [Why did the day sheet go from four to two?](Demo-booking-history)

## Check the result and finish

Compare provider links, bookings and tasks independently. Keep the change history. Reset only the isolated exercise copy.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
