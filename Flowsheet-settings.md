# Set up a flowsheet and see who gets each row

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

A flowsheet can have a clinic layout and a provider's changes at the same time. Try the following with a new practice sheet and two existing measurement types.

## Create the sheet

Open **Administration → System Management → Create New Flowsheet**. Enter a **Name** and the training installation's **Trigger**. The form also has colour fields. Choose **Create**. For a sheet already on file, start at **Manage Flowsheets**.

![System Management menu in Administration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs02.png)

![New Flowsheet with Name, Trigger and two colour fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs03.png)

## Compare the tabs

**Your Patients** applies to the current provider's view. Choose **Add**, select a type, enter a display name and save. We added WT here.

![Empty Your Patients list and the message explaining its scope](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs04.png)

![WT configured in the provider view](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs06.png)

Switch to **All Patients**. Add HT and save. This tab holds the clinic layout. You won't see the personal WT addition in this list.

![Add form at the clinic level](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs09.png)

![HT with its clinic display name before saving](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs10.png)

Open the eChart of a training record that matches the trigger. Open the new sheet under **Measurements**. The two rows now appear together.

![Named flowsheet available from the chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs12.png)

![Both provider and clinic rows on the open sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs13.png)

## Hide a row for this provider

In **Your Patients**, use the hide control for HT. Reopen the chart sheet. WT remains. Switching to **All Patients** in the editor still shows the clinic entry. Return to **Your Patients** and use **Show this measurement** to put HT back.

![Provider list with both codes before hiding one row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs15.png)

![The provider sees just one item in the chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs19.png)

![Show control for the hidden clinic row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs20.png)

![Both items visible again](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-flowsheet-settings-fs24.png)

[Add two cards to a personal Health Tracker and take one away](Demo-tracker) · [Read a flowsheet and preview a selection](Health-Tracker) · [Create a field for a measurement group](Custom-measurement-types)
