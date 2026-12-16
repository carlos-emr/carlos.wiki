# Find documents by part of the description

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Try looking up a letter when all you remember is the word Office. The example reads the saved document description and returns just the document number, type and observation date.

[Download desk-04.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-04.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 04 - Document matches** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 04 - Document matches in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-document-search-rep04run.png)

## Find the matching file

Our result shows document **4970** under **others**. From Jo’s Master Record open **Documents**. Find the entry by type and observation date, then check the description **Office tour - practice letter**.

![Desk 04 - Document matches results with document_id and kind and observed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-document-search-rep04out.png)

The example includes active document rows with active chart links. A word visible only inside a scanned PDF will not match a description search. Changing the description can change the result even when the file stays the same.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 04 - Document matches with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-document-search-rep04xml.png)

</details>

[Change a document’s description or replace its file](Document-details) · [Documents and faxes](Documents-and-faxes) · [Put a description button on Incoming Docs](Document-description-templates)
