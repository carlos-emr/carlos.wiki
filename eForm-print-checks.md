# My form looks right on screen. What about the PDF?

[Customization handbook](Customization-handbook) / [Forms and eForms](Forms-and-eForms)

**Practice demo** · [Compare the editable receipt, print view and filed PDF](Demo-receipt-check)

Use a training form with a long surname, a comment on the last line and a mark in a box near the edge. Open it in the chart, save it and reopen the saved copy. Now you have a particular version to compare with the output.

![Subject and patient form toolbar with Print and Download](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-subject-and-patient-form-toolbar-with-print-and.png)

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
