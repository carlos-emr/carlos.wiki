# Which bookings have no same-day copy of a form?

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

The December appointment is on file and Jo has three saved copies of a form. Why would the booking come back in a missing-form search?

[Download desk-03.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-03.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 03 - Form check** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 03 - Form check in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-check-rep03run.png)

## Compare the two dates

Look at **booked**. Our example returns December 22. Open Current eForms. All three copies of **Copy request - training** are dated December 16. None has the same date as the appointment.

![Desk 03 - Form check results with booked and starts and booking_status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-check-rep03out.png)

The test is same chart, same calendar date, exact template name and current form status. It can match a form made for another booking that day. It also includes cancellations. The row alone says nothing about whether anyone needed a form.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 03 - Form check with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-check-rep03xml.png)

</details>

[Count saved copies of one eForm](Report-form-copies) · [Forms and eForms](Forms-and-eForms) · [Book, move and cancel appointments](Appointments-and-schedules)
