# Set up provider schedules and booking options

[Home](Home) / [Clinic administration](Clinic-administration) / [Appointments](Appointments-and-schedules)

Start with a provider record, the relevant site or group and an agreed calendar. A provider can exist in the directory before a bookable schedule exists. Test changes in a future training period with a fictional patient.

## Create or change availability

![Schedule Template Setting with provider selector, holidays, template codes and template settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/provider-schedule.png)

*Choose the intended provider. Review holidays and template codes before applying a schedule.*

1. Choose **Administration → Schedule Management → Schedule Setting**. Check the selected provider and calendar period before making changes.
2. Use **Template Code Setting** to review the meanings of the codes on the day template. Check **Holiday Setting** for closures that affect the period.
3. Choose the provider, inspect the week settings and preview the day templates. Check start and end dates and each weekday against the planned hours. Include a non-working day in the check.
4. Choose **Next** to apply the period and examine the calendar. Open a particular day to review the day's assignment. A period deletion can affect **every date in its range**. Review current bookings and obtain the clinic's approval before changing established availability.
5. Return to the day sheet as a member of the booking team. Check the first and last day, a holiday, a regular day and a date outside the new period. Open an available slot and confirm provider and time.

<details>
<summary>Show the template time grid</summary>

![Public schedule template editor with template name, summary and time grid](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/template-settings.png)

*This example is in the shared Public context. Verify the scope before changing a template that may affect multiple schedules.*

</details>

## Make appointment types and statuses understandable

![Schedule Management menu showing Appointment Status Setting, Appointment Type List, groups and prevention notifications](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/schedule-menu.png)

*Check whether you are changing availability, a booking type or a status. They are separate settings.*

| Setting | Effect on office work |
| --- | --- |
| **Appointment Type List** | Add or edit a type, save, then verify that **Type** offers it in a fresh appointment editor. Review duration before booking. |
| **Appointment Status Setting** | Review the status label, availability and local meaning before editing, enabling or disabling a status. Verify both the editor and day sheet. |
| **Add a Group** | Check membership with a booking user. Group visibility and an individual provider's actual available times are separate checks. |

The packaged **ENABLE_EDIT_APPT_STATUS** default is **yes**. With the feature disabled, the status administration page is hidden and the booking editor can show text instead of a menu. Ask the operator to check the installation if both change together.

### Where do the colours on the day sheet come from?

Choose **Appointment Status Setting**. In **Appointment Status Manager**, read across a row for its code, description, background colour and activation controls.

![Appointment Status Manager with colour samples and Edit and Disable links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/status-admin.png)

*The short code and the longer description belong to the same status. The colours shown here are from the training clinic.*

Here’s the result of selecting **Here** in the booking editor. Compare the green row with **Here** in the colour list above. [Follow this time change](Appointments-and-schedules#move-the-same-booking).

![The same day sheet with 10:00 free, Jo in green at 10:30 and the earlier booking unchanged](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-moved.png)

### Where’s the default length of a booking?

Open **Appointment Type List**. The top row is for a new type. Existing types appear underneath with **Edit** beside them. In this example the extended visit is 30 minutes and the standard visit is 15.

![Appointment Types showing duration, reason, notes, location and resources for three local types](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/appt-types.png)

*The type can fill in several fields at once when you open a booking.*

Here’s the **Type** menu on the booking side. Compare the [two selections on the same 1 pm slot](Preparing-your-clinic#check-an-appointment-type).

![Type menu open on a 1 pm booking showing the same extended, standard and virtual visits](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-types-in-booking.png)

### Who appears in the Group menu?

Open **Search/Edit/Delete Groups** to see groups beside their members. The blue **New Group/Add a Member** button opens a list of providers.

![Schedule group list with group names, members and the New Group/Add a Member button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/group-admin.png)

*The red button acts on the selected rows. Use the blue button to open the member list.*

![New Group screen with a group name field and a checkbox beside each provider](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/group-edit.png)

*The name box takes up to ten characters. Group membership determines who appears together. The schedule template supplies the times.*

For the small stop signs beside appointments, see [day sheet notification settings](Recall-and-annual-review).

## Where do measurement fields come from?

Open **Administration → System Management → Customize Measurements**. **Edit Measurement Group** is where you’ll find an existing collection such as Vitals. **View All Measurement Types** lists individual types. **View Mapping** shows the configured mappings.

[See the five types in the Vitals group, the validation table and the source mappings](Measurement-groups).

## Check clinic-wide changes

Make one change at a time and record who approved it, the prior value and where to check the effect. Review letterhead and contact details on a newly generated form, a changed document category in filing, and an Inbox change with a synthetic message. Keep personal display settings separate from clinic defaults.

[Account setup](Accounts-roles-and-access) · [Chart display](Chart-display-and-ChartSpace) · [Inbox routing](Inbox-routing-and-coverage) · [Form library](Form-template-management)

## More illustrated guides

- [Set up a provider’s first week](Build-a-provider-schedule)
- [Change one day, leave the rest of the week alone](Schedule-exceptions)
- [Put a group of names in Messenger](Messenger-groups)

## Change the choices on the schedule

- [Change an appointment status label or colour](Appointment-status-colours)
- [Set the defaults for a booking type](Appointment-type-defaults)
- [Add a clinic to the site list](Satellite-sites)
