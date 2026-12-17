# Check a PDF or CSV beyond the browser preview

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

Test on generated files in an isolated workspace. A browser preview can be a web page that displays the file. Capturing that page alone doesn’t establish that you have the file bytes.

## Four PDF layouts

Open the practice Master Record, expand **PDF / Labels** and try the four PDF choices. Record the underlying documents with distinct filenames. [The visual comparison](Label-output) includes the full pages. The commands below use our local filenames and the Poppler tools.

```bash
file real*.pdf
sha256sum real*.pdf
for f in real*.pdf
do
  echo "$f"
  pdfinfo "$f" | grep -E '^(Pages|Page size):'
done
```

![Four PDF files, four digests and one page per document](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devcompare.png)

![Page sizes for the envelope and three labels](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devdownloads.png)

The general label and chart label both measured 350 × 75 points. Page size alone wouldn’t catch a swapped link. Compare the rendered output and text.

```bash
pdftotext realLabel.pdf -
pdftotext realChart.pdf -
```

![Different general and chart label text, including the literal null value on one line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devlabels.png)

The training general label displayed `Dr. null`. Capture the label choice and the fictional field state with a regression report. Don’t fill in invented details just to change the picture. Digests identify a particular file. A newly generated PDF can have different metadata even if the visible layout matches.

## One CSV with an empty field

Use [the template exercise](Demo-template-search) on the source training copy. Compare the export with [the reference CSV](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair-source.csv) only when the fixture values agree. Here is our exact comparison.

![The CSV matched the reference bytes and preserved the empty city column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devcsv.png)

For a different database, compare the header, row count, field count, local identifiers and blank fields. Use a [CSV reader](Developer-report-export) so quoted commas and line endings are handled correctly.

## Check the files inside an archive

List archive members before writing upload instructions. These three downloads look similar. One contains three standalone HTML files. The other two include package metadata, and just one carries the PNG.

![File listing for the three-form collection and both Desk mark packages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devarchive.png)

![Twelve standalone XML definitions in the report collection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-verify-downloads-devxml.png)

Confirm which file the [reader will select](Practice-downloads). A ZIP of examples may contain several independent files.

[Follow one report from the screen into a CSV](Developer-report-export) · [Which PDF did the label menu make?](Label-output) · [Find the existing template and check the CSV](Demo-template-search)

[Read the matched label comparison](Demo-label-text#what-changes-the-provider-line) · [Check a downloaded receipt against the filed copy](Demo-receipt-check#what-did-download-add)
