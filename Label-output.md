# Which PDF did the label menu make?

[Home](Home) / [All topics](Contents) / [Front desk](Office-staff)

We opened the same fictional Master Record four times and compared the output. You can follow these pictures without a printer. Use **M → PDF / Labels** on the display page.

![The expanded PDF and Labels menu above Jo’s record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-labelmenu.png)

## An envelope and an address label

Choose **PDF Envelope**. The preview is wide and there’s a lot of white space around the address.

![PDF Envelope in the open menu](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-labelenvelope.png)

![The one-page envelope in Chromium with the address set into the page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualenvelope.png)

![The complete envelope page rendered directly from CARLOS](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-realenvelope.png)

Choose **PDF Address Label** on the same record. Look at how closely the page fits the lines of the address.

![Address label selected beside the other label types](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-labeladdress.png)

![The smaller page in the browser PDF viewer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualaddress.png)

![Address label from CARLOS with three lines of text](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-realaddress.png)

## The two longer labels

**PDF Label** puts the name first in this example. The text `Dr. null` appeared in our output. Treat it as a display issue to check. Review the source fields and the generated copy before using any label.

![Location of PDF Label between Envelope and Address Label](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-labellabel.png)

![Single page for PDF Label in the viewer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actuallabel.png)

![General label with name at top and Dr. null on the second line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-reallabel.png)

**PDF Chart Label** puts the name near the bottom. The phone and address moved too.

![The PDF Chart Label choice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-labelchart.png)

![Chart label open as a single page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualchart.png)

![Chart label from the same record with the phone first](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-realchart.png)

[See the two same-size labels and their extracted text](Demo-label-text). The general label showed `Dr. null` with the provider blank. It printed a name when a provider was present in the same test record.

## Compare sizes before choosing paper

| Output from this installation | Page width × height in PDF points |
|---|---|
| Envelope | 684 × 297 |
| Address label | 229 × 74 |
| Label | 350 × 75 |
| Chart label | 350 × 75 |

We checked the downloaded pages. Physical stock, tray alignment and printer scaling need a local test. **Print Label** opens a separate page with quantities and positions.

![Patient’s Labels with columns for label, number and location](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-printlabel.png)

Close the previews and confirm the same Master Record is still open. [Print the workstation check sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Print-check.pdf).

[Print an envelope, label or appointment card](Print-labels-and-envelopes) · [Why did I get a setup screen instead of a PDF?](Tip-print-view)

[Compare the same label with a blank and a populated provider field](Demo-label-text#what-changes-the-provider-line).
