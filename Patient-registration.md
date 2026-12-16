# Find, register or update a patient

[Home](Home) / [Office staff](Office-staff) / [Appointments](Appointments-and-schedules)

Start with **Search**, even when the caller believes this will be their first visit. An existing record may use an earlier surname, a different spelling or a previous contact number. A duplicate can split results, medication history and follow-up.

## Find the Master Record

![Patient Search showing the name selector, search box and Inactive and All options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/search.png)

*Check the search scope before creating a new record. · Beta11 demo*

1. Choose the search method that matches your information, such as name or **Chart No**. Search and compare possible matches. Broaden the name search if punctuation, spacing or a recent change could affect the match.
2. Check at least two independent identifiers using your clinic's procedure. A shared phone or address is a poor way to tell relatives apart. Confirm the health number's issuing authority when applicable.
3. Open the matching **Master Record** and check the banner again. Choose **Show all fields** for omitted details or **History** where available. Open **E-Chart** for clinical history.
4. When two records may describe one patient, stop and follow [duplicate record review](Duplicate-records-and-consent). If access is restricted, ask the authorised records lead to resolve it.

### If a name search misses the patient

Choose **DOB**. The beta11 search accepts a full date (`1985-06-15`), a year and month (`1985-06`) or a year (`1985`). Start with the narrowest reliable value. Check **Inactive** or **All** if the person may have left and returned. A partial date can return many people, so verify the full date and another identifier before opening a chart.

### Can I search by just the month?

Yes. Select **DOB yyyy-mm-dd** and enter the year and month. We tried `1990-01` in the training clinic and got four matches. You can use the same box to narrow the list.

![Patient Search with DOB selected and four fictional matches for January 1990](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/month-of-birth.png)

*The search term appears again just above the rows.*

![The full date 1990-01-15 leaves a single result for Jo Example-Robin](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/date-of-birth.png)

*Adding the day narrowed this list to one name. Other patients can share a birthday.*

## Register someone new

![No results for a fictional family name with Create Demographic at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/no-match.png)

*No rows appeared in this search. Check other spellings, a birth date and inactive records before adding a patient.*

After checking for an existing record, choose **Create Demographic** from the no-match search. Enter names, date of birth, contact information, coverage and provider details using the fields required at your clinic. Check the health number and version or expiry separately. Leave unconfirmed optional details blank where allowed.

![Add Record screen with name, contact details, birth date and coverage sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/new-patient.png)

*This fictional example is partly filled in. Check the required fields and distinguish residential and mailing addresses.*

Review [address and unit](Master-Record-and-addresses), telephone extensions, preferred contact method, consent and responsible provider. Choose **Add Record** once. On confirmation choose **Go to record** and check the newly assigned number and patient details. If the response was lost, search again before creating a second record.

![Successful Addition of a Demographic Record with the Go to record link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/added.png)

*Use Go to record to check the saved patient. The success message means the record was already created.*

## Change an existing record

Choose **Edit** on the primary Master Record. Change only the intended fields and choose **Update Record**. Reopen the record and check the changed values. Verify the contact information in the next newly generated label or letter. Old documents can retain the previous address.

If another person edited the record while this window was open, compare the latest details before reapplying any changes. For an unintended wrong-patient edit, preserve the time and action privately and follow [chart correction](Chart-corrections) and privacy procedures.

[Change phone or fax](Patient-contact-and-follow-up) · [Appointments](Appointments-and-schedules) · [Record requests](Patient-record-requests)

## More illustrated guides

- [I know the patient is in CARLOS. Why can’t I find them?](Tip-patient-search)
- [What goes where on the Master Record?](Master-Record-fields)
- [Why are there two status fields?](Patient-status-and-enrolment)
