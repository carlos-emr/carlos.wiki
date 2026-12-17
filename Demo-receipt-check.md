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
| **Download** on the reopened receipt | The first test saw no download event and both lists still showed one receipt. A [later run](#what-did-download-add) received a PDF and found an additional row in Current eForms. Check both lists before trying again. |

![One receipt in Current eForms after the Download check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-eagain.png)

![The document list on reopening, still showing a single filed receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-edagain.png)

If the form looks right but the output differs, record the **template, subject, button and output window**. That gives the person checking the template a specific route to reproduce.

[My form looks right on screen. What about the PDF?](eForm-print-checks) · [Follow a reference from a blank slip to a filed PDF](Demo-desk-slips) · [File an eForm as a chart document](eForm-to-documents)

## What did Download add?

**One local PDF, another editable row and no extra filed document.** That’s what happened with the training **Desk receipt** on this copy. Different templates can behave differently.

### Count before you click

After earlier exercises we had two matches for **receipt E-21**. A successful **Download** from a reopened receipt brought that count to three. Here’s how we checked it again, starting with those three rows.

![Three matching Desk receipt entries before the second download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-checklist.png)

We opened the first match. The saved reference was **E-21**, the desk was **East desk** and the last field said **Practice desk**. The local form number in this check was **57**. You can match the fields and subject without looking up an internal number.

![Desk receipt opened from the first row with the three test values and Download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-checkopen.png)

Compare the browser’s print layout. The controls have disappeared. We hadn’t clicked **Print** or added another document.

![Print layout with the three saved values and no toolbar](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-checkprint.png)

### Check the file and both lists

1. Choose **Download** once. Check the browser’s download list and open the file. Here the download was a one-page PDF, **36,550 bytes**. Look at the last line as well as the fields.

![Downloaded Desk receipt PDF with East desk, E-21 and Practice desk](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-checkpdf.png)

2. Refresh **Current eForms**. Search for **receipt E-21** again. There were now **four** rows. We opened them individually and confirmed four separate form numbers, **58, 57, 47 and 27**. The new row had the same subject as the others.

![Current eForms with four results for receipt E-21 after Download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-recount.png)

3. Return to the same Master Record and open **Documents**. Only **one** line had the description **Training receipt E-21**. We didn’t click **Add to Documents** again.

![Document Manager with a single Training receipt E-21 among other files](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-checkdocs.png)

The existing filed PDF and the download had the same byte count and rendered identically. Their file hashes differed. The comparison below reads the downloaded file first and the stored file second. Matching text alone doesn’t establish that two files are identical.

![Different SHA-256 digests and the same three values extracted from both PDFs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-receiptcheck.png)

If a repeated subject appears, check the modification details and open the matching entries before acting. Leave extra rows intact for review. An additional form row doesn’t tell you whether a PDF was filed.

## Check the result and finish

Reopen the filed PDF, the saved form and the local copy separately. Remove the local test file after comparison.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
