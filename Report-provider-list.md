# Count charts by assigned provider

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Who appears when you group the two training records by their provider field? Compare the answer with the appointment report.

[Download desk-07.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-07.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 07 - Assigned charts** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 07 - Assigned charts in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-provider-list-rep07run.png)

## Read Unassigned

Both practice records have an empty provider field. The two appear together under **Unassigned** even though Jo has an appointment with provider 999998.

![Desk 07 - Assigned charts results with assigned_provider and charts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-provider-list-rep07out.png)

Open the chart’s **Master Record** to check the assignment. For a list of individual records, use **Report → Demographic Report Tool**, select the provider criterion available on your installation and include the demographic number as an output column. Check the patient status filter before comparing totals.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 07 - Assigned charts with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-provider-list-rep07xml.png)

</details>

[How many bookings and how many charts?](Count-bookings) · [Reassign charts to another provider by last name](Update-patient-provider) · [Run a report and explain the total](Reporting-and-data-quality)

[See the booking and saved MRP on the same record](Demo-provider-columns).
