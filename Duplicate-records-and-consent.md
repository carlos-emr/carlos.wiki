# Find possible duplicates and the consent fields

[Home](Home) / [Patient Search](Patient-registration) / [Clinic administration](Clinic-administration)

Two records with the same name? **Patient Search** finds the records. A separate administration screen shows which records are linked by a merge. The electronic communication consent field lives on the individual Master Record.

[Follow two fictional numbers before and after linking](Demo-linked-records). Compare the ordinary search with the two administration searches.

## See the two record searches

Open **Administration → Data Management → Merge Patient Records** with an authorized account. The screen offers **Name**, **Phone**, **DOB**, **Address** and **HIN**. These examples are searches only. We left every record unchanged.

<details>
<summary>Show the Data Management menu</summary>

![Data Management menu showing Merge Patient Records alongside provider reassignment, import and export](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/data-menu.png)

*Merge Patient Records opens the search form.*

</details>

![Merge Patient Records with a shared search field above Search and Search Merged Records](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/merge-person.png)

*The two buttons use the same field.*

**Search** looks for records that could be selected for a merge. We entered `Example` and found one row for Jo. The demographic number is a link. Look closely at the far left. There’s a square selection box and a round **Main Record** control.

![Search for Example showing one result, an unchecked selection box and a separate Main Record radio button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/merge-sample.png)

*Searching alone leaves both controls empty.*

**Main Record** designates the primary record. **Merge Selected Records** changes the relationship between the selected records. A linked source record can become read-only. Similar names alone can’t establish a duplicate. Keep this action for confirmed duplicates under your clinic’s records policy.

**Search Merged Records** opens the other list. In this example there are no merged records. The action beneath the table changes to **UnMerge Selected Records**. An unmerge is another change to the records. It can’t decide where entries made after the merge belong.

![Search Merged Records results with no rows and an UnMerge Selected Records button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/merge-check.png)

*The heading at the top still says Merge Patient Records. The button beneath the results tells you which list is open.*

## Find Electronic Communication Consent

Open **Master Record → Edit → Privacy Consent**. Read the circles beside **Opt-In** and **Opt-Out**. The sentence above them describes what the field covers. It’s visible even when neither circle is filled.

![Electronic Communication Consent with empty Opt-In and Opt-Out radio buttons and a Clear button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consent-scope.png)

*Neither option is selected for Jo. You can still see the description above the buttons.*

**Opt-In** and **Opt-Out** store different choices. **Clear** removes a recorded choice after confirmation. **Update Record** saves edits to the Master Record. Reopen the same record to see the current setting. The contact’s own **Consent to Contact** field is on [Manage Contacts](Contacts-and-care-team).

[Phone and address history](Patient-contact-and-follow-up) · [Privacy and audit](Privacy-and-audit) · [Print Notes](Patient-record-requests)
