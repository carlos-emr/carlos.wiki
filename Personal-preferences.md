# Set up your own CARLOS workspace

[Home](Home) / [Sign in and navigate](Signing-in-and-navigation) / Provider Preferences

On the schedule select your name, labelled **Edit your personal setting**. Check which account is active. Expand one section, record its starting value and change one setting. Choose **Save All Preferences** and reopen the relevant screen. A setting marked **auto-save** can take effect immediately.

| What you want to change | Open |
| --- | --- |
| Schedule hours, group, weekends or slot interval | [Schedule & Appointments](Signing-in-and-navigation#change-a-personal-preference) |
| Popups, tabs or size of the encounter window | [Display & UI](#windows-and-navigation) |
| Patient banner, document folders or ChartSpace | [eChart](Chart-display-and-ChartSpace) |
| Consultation list or pasted text | [Consultation](#consultations) |
| Lab review or favourite form group | [Lab, Prevention & Messaging](#results-and-forms) |
| Prescription paper size or printed details | [Prescriptions](#prescription-output) |
| Clinic contact details on appointment cards | [Appointment Card](#appointment-cards) |

## Windows and navigation

In **Display & UI**, try **Schedule Navigation** on the workstation where you normally work. Choose between popups, tabs or the same tab with the schedule menu. Finish open work first. Reopen a chart from the day sheet and check that you can return to the right provider and date.

![Display and UI preferences with encounter window dimensions, schedule navigation and document display](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-display.png)

*If a window opens off-screen, review its size and the maximize option. Check the browser’s site popup settings too.*

## Contact details and defaults

**Contact Information** holds the address, phone and fax used on prescriptions and consultation letters. If the number on a reminder card differs, open **Appointment Card** further down.

![Contact Information section of Provider Preferences showing the address, province, phone and fax fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/provider-contact.png)

*The schedule and contact sections sit next to each other in Provider Preferences.*

Under **Clinical Settings** you’ll find **Default HC Type**, the billing diagnosis code search and **Enable CPP Single Line**. The two stale date settings control when older case notes are flagged and whether the date appears.

<details>
<summary>Show Clinical Settings</summary>

![Clinical Settings with coverage defaults, CPP display and stale date fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/clinical-settings.png)

</details>

## Consultations

Confirm the **Consultation Cutoff Time (months)** and **Consultation Team Warning** settings with the referral coordinator. Review the paste format on a test request. When looking for an older referral, also check the list's team, date basis and completed filter.

![Consultation settings including cutoff in months, team warning and paste format](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-consult.png)

*Reopen the consultation list after saving and locate a known request.*

## Results and forms

**Lab, Prevention & Messaging** groups lab result preferences, the acknowledgement comment box, preventive-care warnings and **Favourite eForm Group**. Coordinate changes to warnings and acknowledgement behaviour with the clinic. For a missing result, check [Inbox routing and coverage](Inbox-routing-and-coverage) before changing preferences.

![Lab, Prevention and Messaging section with lab preferences, prevention warnings, favourite eForm group and recall controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-labs.png)

*The group list reflects the forms available to this account. Ask the template administrator about a missing group.*

## Prescription output

In **Prescriptions**, confirm **Rx Page Size**, the date-of-birth display and the QR code setting. Check a training print on the intended printer. Verify patient details, margins and the whole page. Review quantities for each prescription. Do not change interaction warnings just to clear a message.

![Prescription preferences with print options and the auto-save label beside Rx Interaction Warning Level](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-rx.png)

*Review the auto-save label before changing a clinical warning setting.*

## Billing form and signature stamp

**Billing → Default Billing Form** is the starting form for this provider. **Regional Billing Settings** is a separate link in this section.

![Expanded Billing section with a Default Billing Form selector above Regional Billing Settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/my-billing.png)

*The default belongs to the account shown in Provider Preferences.*

**Signature Stamp** displays the current image. Scroll down inside the panel for **Upload Signature Image** and **Draw Signature**. The upload accepts PNG, JPEG or GIF. The drawing area has its own **Save Drawing** and **Clear** controls. **Delete Signature Stamp** applies to the stored stamp.

![Signature Stamp section expanded beneath Billing in Provider Preferences](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/signature-settings.png)

*The note above Current Signature lists where the stamp can appear.*

<details>
<summary>Show the drawing controls</summary>

![Blank drawing area with Save Drawing, Clear and Delete Signature Stamp beneath it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/stamp-tool.png)

*The blank rectangle is the drawing area. Clear and Delete Signature Stamp are separate controls.*

</details>

## Appointment cards

Review the clinic name, phone and fax printed on reminder cards. Use the correct site details and check a sample before giving one to a patient. Changing the reminder card leaves [bookable hours](Clinic-configuration) under the schedule administrator's control.

![Appointment Card settings for the clinic name, phone and fax printed on patient reminders](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-card.png)

**If the change does not appear**, reopen Preferences to verify the saved value. Check for an existing browser window, a different signed-in account or a clinic-wide control. Restore the previous value if needed. Report the section and option name without sharing a patient screen.

[Personal chart display](Chart-display-and-ChartSpace) · [Appointments](Appointments-and-schedules) · [Manage accounts](Accounts-roles-and-access)

## More illustrated guides

- [Which preference changes this screen?](Provider-preferences-reference)
- [How do I change my favourite eForms?](Tip-favourite-eforms)
- [Why does my chart look different from my colleague’s?](Tip-different-chart)

## Check who sees the change

- [Keep and recover a Scratch Pad draft](Scratch-pad)
- [Why does my colleague have a different button?](Tip-different-controls)
- [Where do I change that setting?](Clinic-settings)
