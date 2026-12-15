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

## Check clinic-wide changes

Make one change at a time and record who approved it, the prior value and where to check the effect. Review letterhead and contact details on a newly generated form, a changed document category in filing, and an Inbox change with a synthetic message. Keep personal display settings separate from clinic defaults.

[Account setup](Accounts-roles-and-access) · [Chart display](Chart-display-and-ChartSpace) · [Inbox routing](Inbox-routing-and-coverage) · [Form library](Form-template-management)
