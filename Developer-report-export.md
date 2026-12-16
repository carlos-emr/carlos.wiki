# Follow one report from the screen into a CSV

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

**Reproduction files** · [Desk pair XML](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-pair.xml) · [Two-row result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair-source.csv) · [Comparison worksheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Report-comparison.pdf)

A report shows five columns. Someone opens the downloaded file and thinks the last column has moved. Trace one known blank from the query through to the CSV parser.

## 1. Fix the input

Use the [Desk pair example](Demo-saved-set) in a fictional clinic. The definition selects two known IDs in the local set and explicitly orders them. The `city` column precedes `matches_now`. The fifth value comes from the query's expression.

![Reviewed Desk pair XML with the selected columns and the explicit order](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-developer-report-export-setdefinition.png)

Read the label and description in **Report By Template** before running it. The [second-clinic exercise](Create-a-report-template#move-a-template-between-two-clinics) shows how this exact template can return no rows elsewhere.

![Run Query screen for the saved practice definition](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setrun.png)

## 2. Compare the screen and file at the same point in time

On the source system we recorded **2 entries**, IDs **3017** and **3059**, then selected **Export to CSV**. The second city cell was empty on screen.

![Source results ordered by record ID with the blank city on the second row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-create-a-report-template-srccsv.png)

Look at the raw text before opening it in a spreadsheet. The consecutive commas after `EXAMPLE-BROOK` delimit an empty **fourth field**. The second file in this picture is an earlier exercise with a temporary surname change. It has the same column order and a different final flag.

![CSV exports of the same report before and during the saved-set name experiment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-developer-report-export-setoutput.png)

## 3. Parse it without spreadsheet conversions

Save the source result as `Desk-pair-source.csv`. Run this in that directory with Python 3.

```python
import csv

with open("Desk-pair-source.csv", encoding="utf-8", newline="") as f:
    header, *rows = csv.reader(f)

assert header == ["record_id", "given_name", "family_name", "city", "matches_now"]
assert len(rows) == 2 and all(len(row) == 5 for row in rows)
assert rows[0] == ["3017", "JO", "EXAMPLE-ROBIN", "Ottawa", "Yes"]
assert rows[1] == ["3059", "ARI", "EXAMPLE-BROOK", "", "Yes"]
```

![Parser output showing five fields per row, two records and an empty second city](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-developer-report-export-setcheck.png)

## 4. Find the first disagreement

| Observation | Start here in the pinned source |
|---|---|
| The query and the results table differ | [SQLReporter](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/report/reportByTemplate/SQLReporter.java) handles the report and its output limits. |
| The table appears but the export is missing | [ReportCsvDownloads](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/report/reportByTemplate/ReportCsvDownloads.java) tracks the stored result and whether an export was withheld. |
| The wrong file or result opens | [GenerateOutFiles2Action](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/java/io/github/carlos_emr/carlos/report/reportByTemplate/actions/GenerateOutFiles2Action.java) selects the result and builds the requested download. |
| The file parses correctly but looks different after import | Compare import options, column types, encoding and leading zeroes in [Report exports](Report-exports). |

For a regression test, retain the fictional XML, input state, five headings, row order and the empty field. Start with [SQLReporterCsvUnitTest](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/test/java/io/github/carlos_emr/carlos/report/reportByTemplate/SQLReporterCsvUnitTest.java) and [GenerateOutFiles2ActionTest](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/test/java/io/github/carlos_emr/carlos/report/reportByTemplate/actions/GenerateOutFiles2ActionTest.java). Check the [spreadsheet export notes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/spreadsheet-exports.md) for the particular exporter under review. Don't assume a billing export and Report By Template share a file format.

[Make a small Report by Template report](Create-a-report-template) · [Yesterday’s two names, today’s one match](Demo-saved-set) · [Take a report into a spreadsheet](Report-exports) · [Capture a walkthrough readers can check](Developer-guide-screenshots)
