# Make a small Report by Template report

[Template Library](Report-by-template) / [Customization handbook](Customization-handbook)

Start with a report that returns one line of training text. This example lets you check the title, column headings and export controls without reading anyone’s chart. It’s for a reporting administrator on a training installation.

## Write the definition

Download [office0.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/office0.xml) or save this as a plain UTF-8 file with that name. Keep the opening and closing report tags together.

```xml
<report title="Office example" description="One training row" active="1">
  <query>SELECT 'Training desk' AS location, 1 AS copies</query>
</report>
```

The **title** and **description** appear in the Template Library. The **query** produces two columns. The aliases after **AS** supply the headings. The example uses constants, so it doesn’t need a table or any records.

## Add and run

Open **Administration → Reports → Report by Template → Add Template**. Choose the XML file and **Upload & Add**. If your installation offers a text editor, you can enter the complete XML there and use **Save**. Use one route for the example.

![Selected XML file and Upload and Add on the Add Template page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-selected-xml-file-and-upload-and-add-on.png)

![Saved Successfully above the template file chooser](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-saved-successfully-above-the-template-file-chooser.png)

Choose **Template Library**, select **All Templates** and look for **Office example**. Click its name, then **Run Query**. The expected result is one row with **Training desk** and **1**. [Open a CSV or workbook](Report-exports) to compare the headings.

![All Templates with Office example and Office format listed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-all-templates-with-office-example-and-office-format.png)

![Run Query for the report with no parameters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-run-query-for-the-report-with-no-parameters.png)

![One row showing Training desk and one copy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-one-row-showing-training-desk-and-one-copy.png)

*Match the two headings to the words after **AS** in the XML.*

## Add a choice

A parameter supplies a value before the report runs. Download [office1.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/office1.xml) or save this second definition with its own title. Add it as a second template, select **Office format** and set **Format** to **PDF**.

```xml
<report title="Office format" description="Choose an output label" active="1">
  <query>SELECT '{format}' AS selected_format</query>
  <param id="format" type="list" description="Format">
    <choice id="paper">Paper</choice>
    <choice id="pdf">PDF</choice>
  </param>
</report>
```

The parameter ID matches the name in braces. The menu displays **Paper** and **PDF**. The result uses the selected ID. Pick each in turn and compare the single value returned.

![Format set to PDF at Step 1](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-format-set-to-pdf-at-step-1.png)

![The selected_format column containing the lower-case choice ID pdf](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-selected-format-column-containing-the-lower-case.png)

## Keep a working version

**View Template XML** shows what CARLOS stored. Retain a copy before using **Edit Template**. Report definitions can read clinic data. Keep shared templates limited to reviewed, read-only reports and only the columns needed in their output.

![Stored XML for the report with two choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-stored-xml-for-the-report-with-two-choices.png)

[Template groups](Report-by-template) · [Saved searches and patient sets](Patient-sets)
