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

Look for **Office example** under **All Templates** first. If it’s present, compare **View Template XML** with the definition above before using it. Skip the upload for a matching copy.

Open **Administration → Reports → Report by Template → Add Template**. Choose the XML file and **Upload & Add**. If your installation offers a text editor, you can enter the complete XML there and use **Save**. Use one route for the example.

> **Did the upload stop?** We saw **403 Forbidden** with a different XML file on both the Ontario and BC practice systems. A shorter search found an older report. That didn’t mean the upload succeeded. Check **All Templates** for the exact title, then try a few words from it. If you can’t confirm the new definition, leave the existing copies alone. [Check the message with your administrator](Tip-report-upload) and [try a built-in report](Demo-local-pair) while you wait.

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

## Move a template between two clinics

**[Download the blank comparison sheet (PDF)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Report-comparison.pdf)** · [Practice definition (XML)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-pair.xml) · [Source result for this run (CSV)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair-source.csv)

When the report works at one desk and comes back empty at another, start by checking what actually travelled. In this exercise we moved the **definition** between two practice clinics. The source had the [Desk pair patient set](Demo-saved-set). Its two fictional members and their local identifiers matter to this query.

### At the first clinic

In **Report By Template**, open **Desk pair - check membership**. Read the description before choosing **Run Query**.

![First clinic's query page for the Desk pair report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setrun.png)

The source returned two records in identifier order. Both match flags were **Yes** in this run. Ari's city was blank. Choose **Export to CSV** and compare the first line and both records with the file above.

![Two results on the first system with the second city empty](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-create-a-report-template-srccsv.png)

Keep the first clinic’s result for comparison. The next example follows a successful upload. If the receiving server refuses the file, [check whether a title was added](Tip-report-upload) before continuing.

### At the second clinic

1. Use an account permitted to manage templates. Review the query first. This practice report is restricted to the two invented records.
2. Choose **Add Template**. Select the same XML and use **Upload & Add**.

![Desk pair XML selected for upload on the receiver](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setxml.png)

![Receiver confirming the template was saved](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-cookbook-rep06feedback.png)

3. Locate the new title in **Template Library**. Check the report group and the access expected by the person who will run it.

![Two templates in the receiving clinic's library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-create-a-report-template-tranlist.png)

4. Open it and read the description again. We used the same definition with no changes to the query.

The query controls look the same as in the first picture. Check the receiving clinic’s name and **View Template XML** before you click **Run Query**. Here the result file is the useful comparison.

![Report returning no results in the new library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-create-a-report-template-trancsv.png)

**“The query returned no results”** is what we saw. CARLOS accepted the template. This clinic didn't have the matching local combination of set membership and fictional records. It offered no results table to export. On the worksheet that is **zero screen rows** and **no file**.

The older [Desk pair CSV](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair.csv) shows a different point in the exercise, after a temporary name change. Keep the definition, input conditions and export together when comparing results. [Trace the columns into the file](Developer-report-export).

## Keep a working version

**View Template XML** shows what CARLOS stored. Retain a copy before using **Edit Template**. Report definitions can read clinic data. Keep shared templates limited to reviewed, read-only reports and only the columns needed in their output.

![Stored XML for the report with two choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-stored-xml-for-the-report-with-two-choices.png)

[Template groups](Report-by-template) · [Saved searches and patient sets](Patient-sets)
