# Turn a blank PDF into an eForm

[Customization handbook](Customization-handbook) · [Visual editor](Visual-eForm-editor)

Have a two-page PDF you’d like to fill in from the chart? In the **Visual eForm Editor**, open **Page Setup → Import PDF**. The original page becomes a background. The boxes you put on top are the parts you can type into.

Start with a **blank** copy. A name printed on a scan becomes part of the picture and will be visible each time the clinic opens the template.

**Try it with the same file.** Download [Copy-request.pdf](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Copy-request.pdf). It contains two blank pages and no patient details. In **Page Setup** leave **PDF fields first** selected, click **Import PDF** and choose the downloaded file. Wait for **Review fields**.

![Page Setup on the right of the blank canvas](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-page-setup-on-the-right-of-the-blank.png)

*The import controls are above Orientation.*

## Which import option do I want?

| What you’ve got | What to try | What CARLOS looks for |
| --- | --- | --- |
| A PDF you can already fill in on your computer | **PDF fields first** | Existing PDF controls plus extra lines and boxes. |
| A scan with printed boxes | **Visual detection** | Lines and boxes in the page image. |
| A layout you want to place by hand | **Background only** | Just the page image. Add fields yourself. |

![PDF fields first, page scope and detection controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-pdf-fields-first-page-scope-and-detection-controls.png)

## Look through the suggestions

Each highlighted area represents a proposed field. Switch off any suggestions you don’t need. Check both the name and the **oscarDB** tag. The name identifies the field on this form. The tag tells CARLOS what to put in it from the chart.

A box labelled “Name” can belong to the patient, the sender or another person. If you want the box left blank, leave the tag empty. [See how to choose automatic fields](eForm-automatic-fields).

**Apply** adds the fields to the editor. **Undo last batch** backs out that group of changes before a save. You can move a box after it’s been added.

For the practice file we kept the name, birth date, address, phone, date and two format choices on page one. We cleared the heading and the extra checkbox suggestions. On page two we kept the name, birth date, contact name and extension. Use the thumbnail to confirm which box a row belongs to.

The demo reported **Text recognition unavailable**. It still read the embedded PDF fields. For a scan with no embedded fields, check the suggestions closely and put missing fields on the page yourself. The proposals can differ between installations.

![Review fields with the page thumbnail on the left and proposed names and tags on the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-review-fields-with-the-page-thumbnail-on-the.png)

![Unwanted heading and duplicate box suggestions cleared on the first page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-unwanted-heading-and-duplicate-box-suggestions-cleared-on.png)

*In this example the importer has picked up the printed heading as a field. Clearing its tick leaves the heading on the background.*

## A second page or a second copy?

When the editor has an empty first page, the importer can use it. Otherwise it appends pages. If the background is already there, select the page and choose **Detect missing fields** to look again. Importing the same PDF again can give you another copy of the page.

Save, reopen the template and try it on a fictional chart. Look at the first and last fields on each page of the [generated PDF](eForm-print-checks). That’s where small alignment differences become easy to spot.

![Second page of the practice form in the same review window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-second-page-of-the-practice-form-in-the.png)

![Two pages in Page Setup after Apply](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-two-pages-in-page-setup-after-apply.png)

## The file won’t open

- Use an unencrypted PDF up to 20 MiB. XFA-only forms aren’t supported.
- Save up to 20 new pages and about 9 MiB of generated PNGs at a time. A small PDF can expand into large page images.
- Text recognition has a 60-second limit per page. You can add missed fields manually.
- If **Import PDF** is absent, ask the administrator to check `eform.pdf_import.enabled` and your library permissions.

[Import a ZIP instead](Install-and-update-eForms) · [Background images](eForm-images)
