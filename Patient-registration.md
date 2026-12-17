# Find, register or update a patient

[Home](Home) / [Office staff](Office-staff) / [Appointments](Appointments-and-schedules)

**Here for the practice clinic?** [Register Jo and Ari in pictures](Demo-practice-pair) or [try the five search criteria](Search-criteria) on an existing fictional record.

Start with **Search**, even when the caller believes this will be their first visit. An existing record may use an earlier surname, a different spelling or a previous contact number. A duplicate can split results, medication history and follow-up.

## Find the Master Record

![Patient Search showing the name selector, search box and Inactive and All options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/search.png)

*Check the search scope before creating a new record. · Earlier beta 11 example*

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

**Did you already submit the registration?** [Find the saved number before trying again](Demo-repeat-save#check-a-registration).

## Register someone new

![No results for a fictional family name with Create Demographic at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/no-match.png)

*No rows appeared in this search. Check other spellings, a birth date and inactive records before adding a patient.*

After checking for an existing record, choose **Create Demographic** from the no-match search. Enter names, date of birth, contact information, coverage and provider details using the fields required at your clinic. Check the health number and version or expiry separately. Leave unconfirmed optional details blank where allowed.

![Add Record screen with name, contact details, birth date and coverage sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/new-patient.png)

*This fictional example is partly filled in. Check the required fields and distinguish residential and mailing addresses.*

Review [address and unit](Master-Record-and-addresses), telephone extensions, preferred contact method, consent and responsible provider. Choose **Add Record** once. On confirmation choose **Go to record** and check the newly assigned number and patient details. If the response was lost, search again before creating a second record.

![Successful Addition of a Demographic Record with the Go to record link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/added.png)

*Use Go to record to check the saved patient. The success message means the record was already created.*

### Start from an empty appointment

What if you’ve already clicked a time? Here’s the same registration from inside **Make an Appointment**. Our example starts at **11:30** on Tuesday, 22 December. Type the surname in **Patient** and click the magnifying glass.

![The 11:30 appointment editor with Example-Brook in Patient and the search button beside it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-from-booking.png)

We searched for **Example-Brook**. Look for **Create Demographic** at the right of the results. Before adding anyone, try the other search options above and check for an existing record.

![Booking search with No results were found, Inactive, All and the Create Demographic link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-no-match.png)

Choose **Create Demographic**. The small **Patient Search** at the top still contains the lookup term. Enter the name in the **Demographic** section below. Check the required fields further down, including the birth date. Choose **Add Record** when the details are complete.

![Add a Demographic Record with Ari Example-Brook in the name fields and Add Record above them](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-ari.png)

Here’s where that click took us. The **11:30** slot is back and **EXAMPLE-BROOK, ARI** is selected. Check the patient, time and provider. To keep the booking, finish the [appointment](Appointments-and-schedules#make-a-booking) and use **Add Appointment**.

![Appointment editor back at 11:30 with Ari selected and Add Appointment still available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-back-to-slot.png)

### What if I close the booking at this point?

We tried it on the training copy. We closed the editor before clicking **Add Appointment**, then used **Search** on the schedule. Ari was already in the list with a new demographic number.

![Patient Search finds Ari under demographic number 3059 after the booking window closed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-saved-person.png)

Click that number. The blue banner confirms the name. **Appointment History** is the first link under **Appointment** on the left.

![Ari’s Master Record with number 3059 and the Appointment History link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-open-record.png)

Open the history. Ari has **zero** appointments. We can return to the schedule and use this record for a booking. There’s no need to register Ari again.

![Appointment History for Ari with no data and zero entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-empty-history.png)

## Change an existing record

Choose **Edit** on the primary Master Record. Change only the intended fields and choose **Update Record**. Reopen the record and check the changed values. Verify the contact information in the next newly generated label or letter. Old documents can retain the previous address.

![Separate home and work phone inputs with the home extension in its own box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-extensions.png)

![Update Record at the left of the bottom row and Back at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-registration-update-action.png)

[Try changing just the extension and finding both versions](Practice-clinic#2-follow-a-phone-number).

If another person edited the record while this window was open, compare the latest details before reapplying any changes. For an unintended wrong-patient edit, preserve the time and action privately and follow [chart correction](Chart-corrections) and privacy procedures.

[Change phone or fax](Patient-contact-and-follow-up) · [Appointments](Appointments-and-schedules) · [Record requests](Patient-record-requests)

**Patient record not saved?** [Compare the two versions](Demo-two-edits) before replacing another person’s change.

## More illustrated guides

- [I know the patient is in CARLOS. Why can’t I find them?](Tip-patient-search)
- [What goes where on the Master Record?](Master-Record-fields)
- [Why are there two status fields?](Patient-status-and-enrolment)

## Use a card reader

- [Use a card reader in patient search and registration](Health-card-reader)
- [What does a valid card number message confirm?](Tip-card-check)
