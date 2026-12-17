# The labels are the same size. Why is the text different?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day#sign-in) to the practice clinic. Open **Search** and choose a fictional record. We used Jo, number **3017**. No printer is needed.

## Check which preview you opened

On the displayed **Master Record** choose **PDF / Labels**. The page with **Number of Label** and **Location** is the layout screen. It has several examples on the same page.

![Label layout showing previews beside quantity and location controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-printlabel.png)

Return to the Master Record. Choose **PDF Label** and look at the document in the PDF viewer. Read the line with the date of birth.

![The generated PDF Label showing Dr. null](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actuallabel.png)

On our practice record that line ends in **Dr. null**. We reproduced it on the candidate build. [MRP was empty](Demo-provider-columns) on the same example. A [controlled comparison below](#what-changes-the-provider-line) shows how the field affected the same layout on another record. Stop before printing affected output and report the exact choice and build with a fictional example.

## Choose the other 350-point label

Return to the same record. Choose **PDF Chart Label**. The phone number is now at the top, the name is near the bottom and the text beside **Dr.** is different.

![Chart label PDF with the phone at the top and the name near the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualchart.png)

## Compare the address-only choices

**PDF Address Label** gives the name and postal address in a short block.

![Address label PDF fitted closely around the address](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualaddress.png)

**PDF Envelope** places the address on a much wider page.

![Envelope PDF showing the address on a wide page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-label-output-actualenvelope.png)

Close all the preview tabs and [log out](Your-first-day#log-out).

## What changes the provider line?

We kept the same fictional name, address, label choice and page size. On this practice record we compared a blank provider field with a saved provider. Both files came from **PDF / Labels → PDF Label**.

**With no provider saved**, the text beside the date of birth ended in **Dr. null**.

![General PDF Label with Dr. null on the second line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-labemptypdf.png)

**With a provider saved**, the same area showed **Dr. carlosdoc, doctor**. Check the name as well as the layout.

![Same general label with the training provider name beside the date of birth](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-labassignedpdf.png)

We repeated both checks on a second fictional record with a different surname. In each pair we kept the same layout and changed only the provider field.

<details>
<summary>Compare the second pair of PDF labels</summary>

**Blank provider**

![Another fictional surname, with Dr. null on the second line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-secondlabempty.png)

**With a provider**

![The second surname with Dr. carlosdoc, doctor and the address on the line below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-secondlabassigned.png)

</details>

All four pages measured **350 × 75 points**. The extracted text and rendered PDF agreed in each case. This narrows down one way to reproduce the wording. It doesn’t tell us what an empty field should print. Leave the record as it is and report the layout and field state to support. No physical printer was used.

## How we checked the files

On a workstation with Poppler, we used **pdfinfo** on the four saved practice PDFs. Both long labels measured **350 × 75 points**.

![Page sizes for the four saved PDFs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-label-text-papersize.png)

Then we read the actual PDF text with **pdftotext**. The extra word is in the file itself. Adjusting the printer margins would leave the wording unchanged.

![Extracted lines containing Dr. from the two same-size labels](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-label-text-papertext.png)

These were local filenames for the test. For a workstation print check, see [label dimensions and paper](Label-output).

[Which PDF did the label menu make?](Label-output) · [Print an envelope, label or appointment card](Print-labels-and-envelopes) · [Whose name is on this booking?](Demo-provider-columns)
