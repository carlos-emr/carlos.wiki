# How many bookings and how many charts?

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

A provider can have three appointments for two people. This report puts the two counts beside each other for each appointment provider.

[Download desk-02.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-02.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 02 - Provider totals** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 02 - Provider totals in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-count-bookings-rep02run.png)

## Read across one row

**999998** is the appointment provider in our December example. The row shows one booking and one chart. The cancellation still counts in both columns.

![Desk 02 - Provider totals results with provider and bookings and charts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-count-bookings-rep02out.png)

In a training copy, add another appointment for Jo with the same provider in December. Run again. The booking count goes up by one and the distinct chart count stays at one. A second provider would get a separate row.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 02 - Provider totals with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-count-bookings-rep02xml.png)

</details>

[Which bookings fall in December?](Bookings-by-date) · [Count charts by assigned provider](Report-provider-list) · [Print a day sheet](Day-sheet-report)
