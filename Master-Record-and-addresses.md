# Master Record, addresses and patient labels

[Home](Home) / [Office staff](Office-staff) / [Patient registration](Patient-registration)

Use the Master Record to confirm identity, update contact details or print a label. Start with the patient banner. Compare the name and date of birth with a second source, then check the record number. For a family sharing a phone and address, use an identifier that distinguishes the family members.

## Read the record before changing it

- **Next appointment** can be empty after a successful search or unavailable if the search failed. In the second case check the schedule before offering another booking.
- **Show all fields** reveals more of the summary. Use **History** beside a value to see dated entries even if the current field is blank. Press Escape to return to that field.
- Home, work and cell phone histories are separate. A work number may show an extension after an **x**. An unchanged number does not need a new row each time the patient details are saved.
- A saved **alert** appears under the banner. In **Edit**, review the alert field itself. Avoid putting sensitive encounter details in a banner visible during other tasks.
- **Shortcuts** opens the side navigation on a narrow screen. Use **Search Patient** to start another search. Recheck the banner after switching.
- A linked source chart from a merge is read-only. Open the primary chart to make changes. If CARLOS cannot determine the primary chart, stop and refer the conflicting records to the clinic's records lead.

![Fictional Master Record showing demographics, contacts, health care team, Show all fields and Edit](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/master.png)

*Check the banner before changing the record. · Beta11 demo*

<details>
<summary>Show the expanded Master Record</summary>

![Expanded Master Record with patient banner, special information and health care team](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/master-expanded.png)

*Show all fields reveals additional information. Confirm the banner before opening Edit.*

</details>

## Change a mailing address

1. Choose **Edit**. Check whether the change concerns the mailing address, the residential address or both. Read the existing unit number back before replacing a street.
2. Choose **Search** next to the appropriate street. Enter the full Canadian postal code, or choose the province and enter a civic number and the start of the street name. Append a comma and a city to narrow a street search. A comma and house number can narrow a postal code search.
3. Check the list of up to 12 suggestions. Refine the query if you cannot distinguish the street or municipality. **Close** or Escape returns to the unchanged draft.
4. Selecting a suggestion fills the street, municipality, province and postal code together. Review the unit separately. A leading unit as in `7-42 Example St` can carry over. Type other unit formats explicitly.
5. Confirm the full address with the patient. Enter a rural route, post office box, international address or recent change manually if needed. Save, reopen the Master Record and compare the saved values with the requested change.
6. If the application confirms the update but warns it could not reopen the record, use the supplied link or search again. Check the saved record before submitting any further changes.

The packaged lookup searches an offline snapshot. A suggestion cannot confirm delivery or residence. Manual entry remains available when lookup is unavailable. The [package guide](Installation-and-deployment) explains what supplies the index.

![Find Canadian address dialog showing a fictional Ottawa street and unit 5](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/address.png)

*This test used a one-address fixture. Check the unit before saving. · Beta11 demo*

## Where are the envelopes and labels?

Expand **PDF / Labels** from the record with Enter or Space. Tab to the appropriate envelope, address, patient, chart or laboratory label. The editor has its own **Print / Labels** menu. Verify the fields, destination printer and stock before printing a batch. If an old address appears, close the old preview and regenerate it from the saved record. Retrieve printed material promptly.

![Print / Labels menu open at the lower right of Jo’s Master Record editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/labels.png)

*The menu opens upwards. Envelope, address label, chart label and lab label are separate choices.*

[Contacts and care team](Contacts-and-care-team) · [Appointment booking](Appointments-and-schedules) · [Patient contact](Patient-contact-and-follow-up) · [Record requests](Patient-record-requests)

## More illustrated guides

- [What goes where on the Master Record?](Master-Record-fields)
- [Why are there two status fields?](Patient-status-and-enrolment)
- [Print an envelope, label or appointment card](Print-labels-and-envelopes)

## When the search opens over the current record

Choose **Search Patient** while Jo’s record is open. Look at the name above the new search area and the number below it.

![Jo’s Master Record with Patient Search inserted above her demographic information](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-and-addresses-embeddedsearch.png)

Type **Example-Brook**. The new text is a search term. Jo still owns the fields on the screen.

![Ari’s surname in the search area under Jo’s banner](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-and-addresses-inlinename.png)

Choose **Search**. Look for the new name and local number in the results before opening that record.

![Patient Search showing 3059 after searching from Jo’s record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-and-addresses-inlinematch.png)

![Ari’s Master Record with the new name and number on the display](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-and-addresses-ariread.png)

[Try two different searches for the same people](Demo-two-names) · [Check the number fields](Tip-two-numbers)
