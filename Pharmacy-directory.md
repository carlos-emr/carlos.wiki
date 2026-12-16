# Add a branch or change a pharmacy’s contact details

[Rx](Medications-and-allergies) / [Preferred pharmacies](Preferred-pharmacies)

A pharmacy appears on two lists. The clinic directory stores its address and phone numbers. A patient’s list points to the directory entry. Editing the address in the directory changes what other people using that entry will see.

## Find the existing entry

In Rx, open the pharmacy window. Use the name and city together, or search by the phone or fax number. Clear earlier filters between searches. Click **Edit** on a directory row to bring up its fields. Clicking the name itself can add the branch to the patient’s preferred list.

![Directory search fields and the link to add a pharmacy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-directory-search-fields-and-the-link-to-add.png)

*Look above the first row for **add missing pharmacy to clinic database**.*

![The directory narrowed to one branch with several filters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-directory-narrowed-to-one-branch-with-several.png)

*If the match disappears, clear one box at a time.*

## Add an entry

Look for **add missing pharmacy to clinic database** beside the heading at the top. Click the link to open **Pharmacy**. The editor has separate fields for the branch name, address, city, province, postal code, two phone numbers and fax. Email, service location identifier and notes appear further down.

After saving, use the same search again. Reopen the branch with **Edit** to see the stored details. If CARLOS reports a partial update, check the saved row before trying again.

![Pharmacy editor with an example address, phone and fax](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-pharmacy-editor-with-an-example-address-phone-and.png)

*The name and contact details belong to the directory entry.*

![Saved pharmacy in the clinic list while the preferred list is still empty](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-saved-pharmacy-in-the-clinic-list-while-the.png)

## Change one number

Look at **Phone 1**, **Phone 2** and **Fax**. A fax entered in the second phone box can leave the fax column empty. Edit the field, save and read the shared-directory warning. Return to the list and compare the updated row with the selected branch.

**Add**, **Edit** and **Delete** depend on directory permissions. An administrator can check [role access](Accounts-roles-and-access) to `_rx.editPharmacy`. The preferred list has a separate **Remove from List** action for a single patient.

![Existing pharmacy open for an address change](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-existing-pharmacy-open-for-an-address-change.png)

*Check the branch before you save a change here.*

[Phone and fax formatting](Phone-and-fax-review) · [Rx printouts](Rx-print-and-history)
