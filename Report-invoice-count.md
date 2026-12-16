# Compare Ontario invoice counts by chart provider

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

On our Ontario training installation, the two practice charts have appointments and no December invoice headers. What does that look like in a report?

[Download desk-11.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-11.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 11 - Ontario invoices** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 11 - Ontario invoices in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-invoice-count-rep11run.png)

## Keep zeroes visible

The **Unassigned** group appears with **0** invoices. A left join keeps the chart group even when there is no matching invoice. Counting a field from the invoice gives zero in that case.

![Desk 11 - Ontario invoices results with chart_provider and invoices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-invoice-count-rep11out.png)

This groups by the provider on the chart. To review a billing provider’s work, use **Administration → Billing → Invoice Reports**, select the provider and dates, then check the billing type and status filters. An invoice can have several service lines. No return or payment is read by the example.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 11 - Ontario invoices with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-invoice-count-rep11xml.png)

</details>

[Find an Ontario invoice, payment or statement](Ontario-billing-reports) · [Find a bill or a payment](Billing-and-payments)
