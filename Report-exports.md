# Take a report into a spreadsheet

[Report by Template](Report-by-template) / [Reporting](Reporting-and-data-quality)

Open the report and click **Run Query**. Look below the last row for **Export to CSV** and **Export to XLSX**. If all you see is a list of template names, open the report name first.

## Try a one-row example

Run the [Office example](Create-a-report-template). Write down the headings **location** and **copies** and the values **Training desk** and **1**. Download each format and compare the first row.

| Output | What to expect |
| --- | --- |
| CSV | A text file. Use the spreadsheet’s import window to choose the delimiter and identify columns that need to stay as text. |
| XLSX | A workbook. Open it directly and compare the first and last rows with the report. |
| Print | A printable view. Check the page count and rightmost columns in the preview. |

Here’s the entire CSV from the example. The comma separates the two columns.

```text
location,copies
Training desk,1
```

The workbook showed the same headings and text. Its second cell in the data row held the number `1`. If a spreadsheet puts the whole CSV on one line or in one column, choose comma as the separator when you import it.

![Result table with Print, Export to CSV and Export to XLSX](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-one-row-showing-training-desk-and-one-copy.png)

## Where did the leading zero go?

A spreadsheet can interpret an identifier such as `00123` as the number 123. Open the original CSV in a text viewer. If the zeros are there, import that column as text. Dates and long identifiers can also be reformatted on opening.

## I filtered the table to one row

Try typing `north` into **Search** above the table. Our one training row disappears. Clear the box and it comes back. You haven’t changed the report definition. Report parameters determine what the query returns. Check the downloaded row count separately before relying on a display filter to limit an export. The **Show** menu changes pagination.

Files you download exist outside the CARLOS chart. A new run doesn’t update an earlier file. Check the date range and provider on the report when comparing two exports.

![Search hiding the training row in the results table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-search-hiding-the-training-row-in-the-results.png)

![The original query shown below the report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-original-query-shown-below-the-report.png)

***Show/Hide Query** helps you check which query produced these rows.*

[Save a patient set](Patient-sets) · [Privacy and audit](Privacy-and-audit)

## Check an export with a known result

- [Take a dashboard total apart and check its CSV](Demo-dashboard)
- [Export a Provider Service Report by month](Provider-service-report)
