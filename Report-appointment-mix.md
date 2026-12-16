# Count appointment statuses by day

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Start with a question you can answer on the schedule. How many rows on a particular date carry the same status?

[Download desk-12.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-12.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 12 - Appointment mix** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 12 - Appointment mix in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-appointment-mix-rep12run.png)

## Compare one date

The sample shows one row for **C** on December 22, with **1** in **bookings**. Open **Appointment History** for Jo to confirm which booking carried that code.

![Desk 12 - Appointment mix results with booked and booking_status and bookings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-appointment-mix-rep12out.png)

A different status on the same day gets a separate result row. Clinic display colours can change. Check the stored code against the local status list before labelling a group. The query counts the current rows, so the previous status of a moved appointment is not an additional booking.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 12 - Appointment mix with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-appointment-mix-rep12xml.png)

</details>

[Which bookings fall in December?](Bookings-by-date) · [Set up provider schedules and booking options](Clinic-configuration) · [Print a day sheet](Day-sheet-report)
