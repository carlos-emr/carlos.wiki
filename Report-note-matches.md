# Search for a word in saved notes

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Find saved note rows containing Practice. This training report returns the observation day, author number and a count. The note text stays out of the result.

[Download desk-10.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-10.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 10 - Note matches** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 10 - Note matches in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-note-matches-rep10run.png)

## Read the day and the author

For author **999998**, December 15 shows two matches and December 16 shows one. Open the training chart and compare the observation dates and revision history.

![Desk 10 - Note matches results with observed and author and matching_rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-note-matches-rep10out.png)

The count uses stored note rows whose archive flag is clear. Separate entries or revisions can contain the same phrase. A row count cannot tell you the number of visits or the number of people. Report access can differ from chart access. Keep this example in a training database.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 10 - Note matches with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-note-matches-rep10xml.png)

</details>

[Find and print one encounter note](Browse-notes) · [What changed in this note?](Chart-corrections) · [Find a note and use the eChart editor](Patient-chart-and-encounters)
