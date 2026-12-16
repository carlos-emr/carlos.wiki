# Prepare your clinic for CARLOS

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Clinic administration](Clinic-administration)

An appointment type entered in Administration should appear when staff book a visit. A form added to the library should be available from the chart. Try one of each in a training copy to see what comes across.

## See the shared settings

Open **Administration** from the schedule. For this example, find **Schedule Management** and **Forms/eForms**. If either heading is missing, check which account you’re using.

![Administration headings including Forms and eForms and Schedule Management](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-admin-menu.png)

### Check an appointment type

Open **Schedule Management → Appointment Type List**. Look at the first two saved rows. **Extended Visit** has a duration of 30 minutes and **Exam Room 2**. **Standard Visit** has 15 minutes and **Exam Room 1**.

![Appointment Types with the duration, reason, notes, location and resources for three training types](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-appointment-types.png)

Now open a free time on the day sheet and click **Type**. You can compare the durations right in the list.

![Type menu open on a 1 pm booking showing the same extended, standard and virtual visits](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-types-in-booking.png)

Choose the extended type. Check **Duration**, **Reason**, **Location**, **Notes** and **Resources**. The location now says **Exam Room 2** and the resource says **ROOM2**.

![Extended Visit selected with 30 minutes, Exam Room 2 and ROOM2 filled in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-extended.png)

Switch to the standard type. The time is still **1 pm**. Now the length is **15** and the location is **Exam Room 1**. Click **Back** to leave this example without booking.

![Same 1 pm slot with Standard Visit, 15 minutes, Exam Room 1 and ROOM1](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-setup-standard.png)

### Check a shared form

Look for **eForm Groups** under **Forms/eForms**. We put two templates in **Office forms**. [The group guide](eForm-groups) shows how to check the members.

![Administration Forms and eForms menu with Manage eForms, Visual eForm Editor and eForm Groups](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-admin-forms-menu.png)

Open a fictional patient’s chart, click **+** beside **eForms** and choose **Office forms**. Look for both templates by name. The number in brackets here counts the templates staff can start.

![Add eForm showing Copy request and Rich Text Letter in the Office forms group](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-add-form-office-group.png)

## Check where each setting appears

Use fictional records in a suitable environment to see how the configured schedule, chart, forms, billing, and incoming work lists look from the relevant account roles. The [clinic configuration](Clinic-configuration) and [accounts](Accounts-roles-and-access) guides explain the controls behind those views. The [patient visit](Patient-visit-walkthrough) guide connects the schedule to the chart and related records, while [technical installation](Installation-and-deployment) covers the server that hosts them.

If a feature is absent, note the account role, clinic configuration, and exact CARLOS build before treating it as a missing installation component. The [help page](Help-and-support) shows where to take a local access or configuration question.

## Related pages

[Clinic configuration](Clinic-configuration) · [One patient, three windows](Patient-visit-walkthrough) · [When CARLOS is unavailable](Downtime-and-return-to-service)

## Confirm the workstation setup

- [Where do I change that setting?](Clinic-settings)
- [Check the clinic screens after an install or upgrade](Workstation-checks)
