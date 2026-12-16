# One reference, a saved form and a PDF

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Ontario beta 11 practice copy · Access to Current eForms and Documents after the [slip exercise](Demo-desk-slips).

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Use the same practice patient and reference throughout.

You search for **E-21** and get two hits in Current eForms. Did someone save the receipt twice? Start with the first column.

## Use the same three details in every window

[Make the two desk slips and receipt](Demo-desk-slips) in the training clinic. The receipt picks up **East desk** and **E-21** from the second slip. We typed **Practice desk** into Received by and **Training receipt E-21** into the subject.

![Desk receipt ready to file with its own subject](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-desk-slips-paperready.png)

Here we used **Add to Documents** once. A confirmation appeared. We checked the chart before touching another button.

![Add to Documents on the floating toolbar](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-to-documents-paperbutton.png)

![Confirmation after filing the receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-desk-slips-paperok.png)

## Count the forms

From Jo’s Master Record choose **Current eForms**. Search for **E-21**. Read across both columns. **Desk slip** and **Desk receipt** are different forms.

![Two matches for E-21 in Current eForms, one receipt and one slip](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-ereg.png)

Type **receipt E-21**. You should be down to one row. Click **Desk receipt** in the eForm Name column.

![Search narrowed to one saved receipt by its subject](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-eonly.png)

![The reopened receipt with the last desk, reference and receiver filled in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-eform.png)

## Compare the print layout

Here is the same saved form with Chromium’s print styles applied. The button bar disappears. Check that all three values still fit in their boxes.

![Print layout of the saved Desk receipt without the editing toolbar](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-epreview.png)

[Download this practice PDF](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-receipt-print.pdf) and compare the last line. This sample was printed to PDF from Chromium in the test. We also extracted the text from the PDF stored by CARLOS and found all three values on both copies. The page margins can differ.

## Find the filed copy

Go back to the Master Record and choose **Documents**. Find the row described as **Training receipt E-21**. Look at its type, creator and timestamp. It is the only receipt here. The other item is a letter.

![Document Manager showing the receipt and a separate office letter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-edoc.png)

Open the description. You are now looking at a PDF. Check the name and the three values again.

![One-page PDF opened from Document Manager](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-efiled.png)

## What about Print and Download?

![The toolbar on a reopened receipt with Print, Download and Add to Documents](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-edl.png)

| What we tried | What we could verify |
| --- | --- |
| **Add to Documents** | One saved receipt in Current eForms and one corresponding PDF in Documents. |
| **Print** on this template | The toolbar check passed for edited, unchanged and preview cases. The test intercepted the print and save requests. It did not exercise a printer or write a chart entry. With the library’s default choice the same check opened a blank page. |
| **Download** on the reopened receipt | The browser test did not capture a download event. When we opened the lists again each still contained one receipt. Check the browser’s downloads before repeating an action. |

![One receipt in Current eForms after the Download check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-eagain.png)

![The document list on reopening, still showing a single filed receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-edagain.png)

If the form looks right but the output differs, record the **template, subject, button and output window**. That gives the person checking the template a specific route to reproduce.

[My form looks right on screen. What about the PDF?](eForm-print-checks) · [Follow a reference from a blank slip to a filed PDF](Demo-desk-slips) · [File an eForm as a chart document](eForm-to-documents)

## Check the result and finish

Reopen the filed PDF, the saved form and the local copy separately. Remove the local test file after comparison.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
