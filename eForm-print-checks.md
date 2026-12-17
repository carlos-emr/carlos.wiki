# My form looks right on screen. What about the PDF?

[Customization handbook](Customization-handbook) / [Forms and eForms](Forms-and-eForms)

**Practice demo** · [Compare the editable receipt, print view and filed PDF](Demo-receipt-check)

Use a training form with a long surname, a comment on the last line and a mark in a box near the edge. Open it in the chart, save it and reopen the saved copy. Now you have a particular version to compare with the output.

![Subject and patient form toolbar with Print and Download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-subject-and-patient-form-toolbar-with-print-and.png)

## Follow a saved answer into two PDFs

The three things to look for are a subject in **Current eForms**, a file in the browser's downloads and a row in **Documents**. Each answers a different question. We used [Desk mark complete](Demo-older-form) and the code **Maple 12** on a training record.

### What did Save keep?

Search **Current eForms** for `Header review 12`. Open the saved subject. This is the editable form, with its code still in the box.

![Saved form found by subject in Current eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-recvlist.png)

![Reopened training form showing the code and lower toolbar](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-recvopen.png)

### What will fit on paper?

This is Chromium's print layout for that saved form. The toolbar disappears. We checked that the header and the code were still visible. A print layout alone doesn't show that CARLOS stored a PDF.

![Browser print layout of the same form with its editing toolbar hidden](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-recvprint.png)

Older templates can handle printing differently. A form that reports an unchanged state can offer a save prompt after printing. An edited form or one without that change detection can save automatically. Cancelling a later save prompt can't recall a print job. See [the receipt comparison](Demo-receipt-check) before assuming that two templates behave alike.

### Did Download work?

We used **Download** on this saved instance. Chromium received a one-page PDF. Notice the subject and the text at the bottom, beyond what the browser print layout showed.

![Downloaded one-page PDF with Maple 12, the subject and the printed footer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-actual.png)

In that run, one editable instance matched when we searched again. With a different template, [Download added a Current eForms row](Demo-receipt-check#what-did-download-add). Check your own list before repeating the action.

![One matching form in Current eForms after the download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-dlafterlist.png)

### Is it in the chart as a document?

We reopened the entry and chose **Add to Documents**. The master record's **Documents** list then had an **eForm** row labelled **Header review 12**.

![Document Manager showing the filed eForm above the two training letters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-print-checks-filelist.png)

We opened the filed PDF separately and checked the same header, value, subject and final line in both outputs. Keep the subject handy if a window closes before you see a confirmation.

The PDF pictured under **Did Download work?** illustrates both views. To verify filing, open the row in **Documents** and compare the subject, **Maple 12** and the footer. A file in Downloads alone tells you nothing about the chart copy.

A previous [Desk receipt test](Demo-receipt-check) didn't capture a browser download. Here we received and opened the file. The form name and the exact button matter when reporting a difference.

## Check the page breaks

Open the PDF and look at the thumbnail strip. Does the page count match the template? Try the first box on page one, the last line on page two and a checkbox near the right edge. A landscape sheet can have different margins from a portrait one when both use the editor’s common page size.

![Page one of the generated PDF with a selected Paper box and the printed footer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-page-one-of-the-generated-pdf-with-a.png)

If the background is present but the answers are offset, inspect the field positions in the [Visual eForm Editor](Visual-eForm-editor). If a background is missing, check the [image library](eForm-images). When the PDF looks right but the paper copy shifts, compare paper size, scale and margins in the browser’s print dialog.

**Two pages in the editor, three in the download.** We used [the practice form](Import-a-blank-PDF) and chose **Download** in a fictional chart. Both page backgrounds were there. The extension was visible on the second page. The last lines of the printed notice ran onto a third sheet on both training systems.

Open the PDF’s page list and look at the last sheet even if it looks empty. If only the footer has moved, check the available space at the bottom of the layout and the print settings. Try any layout change on a copy and compare the next download. The pictures here show the original output.

![Page two showing Training desk and extension 104](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-page-two-showing-training-desk-and-extension-104.png)

![An extra page containing only the final lines of the footer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-an-extra-page-containing-only-the-final-lines.png)

*The two-page design produced three PDF pages on this installation. The last page is easy to miss in a thumbnail.*

## Check the signature area

A saved stamp, ink drawn on the form and a signature line printed on a background are three different things. Reopen the saved copy, then generate its PDF. If only the line appears, see [Where did my signature go?](Tip-missing-signature).

## What happens when a form is faxed?

The outgoing preview shows the pages assembled for that job, including any cover or attachments. Compare the preview with the saved form before leaving it. You can check this part in a training installation without transmitting a fax. [Manage Faxes](Fax-setup-and-delivery) has the separate job history.

The Rich Text Letter has its own [Print, PDF and Download behaviour](Letter-templates-and-printing).
