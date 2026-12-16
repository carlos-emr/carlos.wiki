# Which bookings fall in December?

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Jo has a grey appointment on the schedule. Does it still appear in a report? This example reads stored appointments, including the cancelled ones.

[Download desk-01.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-01.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 01 - December bookings** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 01 - December bookings in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01run.png)

## Find the date

Read **day_booked** and **starts** together. Jo’s 10:30 booking on December 22 has status **C**. Open **Master Record → Appointment History** on the same chart and compare the time and the word **Cancelled**.

![Desk 01 - December bookings results with day_booked and starts and provider and booking_status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01out.png)

The date comes from the appointment itself. Moving a booking across a month boundary changes which run finds it. Hiding grey rows on the day sheet leaves this query unchanged.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 01 - December bookings with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01xml.png)

</details>

[Book, move and cancel appointments](Appointments-and-schedules) · [Where did my appointment go?](Tip-missing-appointment) · [Count appointment statuses by day](Report-appointment-mix)
