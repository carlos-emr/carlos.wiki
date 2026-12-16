# Count saved copies of one eForm

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

One template can have many saved instances. This report counts current copies of **Copy request - training** by saved date across our example charts.

[Download desk-05.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-05.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 05 - Saved copies** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 05 - Saved copies in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-copies-rep05run.png)

## Check the count against Current eForms

Our one result row says **3** under **copies**. In Jo’s Master Record open **Current eForms**, clear the group filter and look at **Additional Information**. Two entries even share a subject.

![Desk 05 - Saved copies results with saved_day and template_name and copies](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-copies-rep05out.png)

The database counts saved rows. The eChart may shorten its list or show the latest copy. A separate day produces another row in this report. Changing the date on a printed background has no effect here.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 05 - Saved copies with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-form-copies-rep05xml.png)

</details>

[Where did my saved eForm go?](Tip-saved-eform) · [Which bookings have no same-day copy of a form?](Report-form-check) · [Build a report table from completed eForms](eForm-reporting)
