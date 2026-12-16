# Find the existing template and check the CSV

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day) with reporting access. This exercise uses the **Desk pair - check membership** report already installed on our [practice copy](Practice-setup). It checks two specific local IDs. For other numbers use [the built-in report exercise](Demo-local-pair). The download in this walkthrough contains fictional rows only.

## Find the title

Open **Administration → Reports → Report by Template**. Choose **All Templates**. Our list has sixteen entries.

![The library before filtering](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-tip-report-upload-libhome.png)

Try typing **Desk** in the small text box. Several titles begin with that word.

![Multiple Desk reports after typing the first word](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-template-search-libfind.png)

An unmatched phrase leaves the column headings and no titles. Clear the box and type **Desk pair**.

![The empty library view produced by a search that matches nothing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-tip-report-upload-libno.png)

![The two-word search leaves one template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-tip-report-upload-libyes.png)

## Open the definition and run it

Choose the title. Check the description and the controls under **Step 1**. This report takes no further input. Choose **Run Query**.

![The training description and Run Query button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-template-search-libdef.png)

![Two returned records in the template result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-template-search-libtable.png)

Read the rows from left to right. On this run both fictional surnames match the prefix. Ari’s city is blank.

## Check the download

Choose **Export to CSV**. Open the file with a text editor or a CSV reader. Compare the header, the two record numbers and the blank city. Keep identifiers as text when opening a spreadsheet.

![The result rows with Print, Export to CSV and Export to XLSX](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-template-search-libexport.png)

[Our reference CSV](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair-source.csv) has **five fields** on each row. The two adjacent commas in Ari’s row keep the last value in the correct column.

Return to the library and clear the filter. Remove the local exercise file when finished. [Review the difference between this run and a changed surname](Demo-saved-set).

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)

[Run the same report on two training copies](Demo-local-pair) · [Make a small Report by Template report](Create-a-report-template)
