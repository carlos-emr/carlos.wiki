# Why are there two status fields?

[Master Record fields](Master-Record-fields) / [Patient Search](Patient-registration)

A patient can have an active chart and a different roster status. Look for **Clinic Status** on the Master Record. The useful clue is the date beside each field.

## Patient Status

The patient status and its date belong to the clinic record. A search limited to active records may miss a person you can find by choosing **All**. Try the same demographic number and change only the search scope. [See the search options](Tip-patient-search).

**Date Joined** and **End Date** are separate fields. The date a chart was opened can differ from the date its status last changed.

![Patient Status, its date and the chart number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-patient-status-its-date-and-the-chart-number.png)

## Roster Status

Look at the roster status, roster date and **Enrolled To** provider together. Termination date and reason have separate fields. Use **Enrollment History** to look back at earlier entries where available. The current provider on the chart can differ from the provider on an earlier enrolment.

![Enrolment dates, provider and termination fields in Clinic Status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-enrolment-dates-provider-and-termination-fields-in-clinic.png)

## Paper chart archive

A paper chart can have its own archived indicator, date and program. Look at those fields when the question concerns a physical chart. The patient’s search status is a separate setting in the same record.

![Archived Paper Chart and archive date above Date Joined and End Date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-archived-paper-chart-and-archive-date-above-date.png)

## Follow a saved change

On a fictional record, note the original status and date. Open **Edit** to locate the two sets of controls. If you save a training change with **Update Record**, return to the display view and check the status beside its date. Then repeat the search with the same filters.

The **Non Rostered Only** option on the [day sheet report](Day-sheet-report) is another place where the enrolment distinction shows up.

![Enrollment History with no previous rows on this practice chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-enrollment-history-with-no-previous-rows-on-this.png)
