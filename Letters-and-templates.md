# Generate a patient letter or compose one in the chart

[Home](Home) / [Clinical staff](Clinical-staff) / [Forms and eForms](Forms-and-eForms)

For standard correspondence use a clinic-approved template through **Generate Letters**. For a letter that needs individual clinical content, use the **Rich Text Letter** eForm if available. Confirm permission, recipient and preferred contact method before preparing either.

## Generate a standard letter

1. Check the Master Record and mailing address. Open **Print / Labels → Generate Letters** where offered. For a selection from a report, inspect the whole recipient list, including any rows selected on other pages.
2. Select the current template and intended patient or patients. Check the template name, signing provider and clinic details. Stop if no patient is selected or a template was retired since the screen opened.
3. Choose **Generate Letters** once. This can create a filed patient document as well as a PDF. For a training run use a fictional patient. If the download is interrupted, check the document list before generating again.
4. Verify the address block, salutation, dates, pages, signature area and enclosures. For a batch, check the separation between recipients before printing or mailing.

### Where did my letter go?

Here’s a complete example using Jo’s fictional record. **Print / Labels** opens this menu. Click the first item, **Generate Letters**.

![Print and label menu with Generate Letters above PDF Envelope and the label options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-menu.png)

The top of the new window says **Choose Letter**. We picked **Practice address check**, the sample we added [below](#replace-a-template-as-a-reporting-administrator). Look just below **Generate Letters** and **Generate Envelopes** for the tick beside Jo’s name. Check the whole selection before clicking **Generate Letters**.

![Practice address check selected with Jo as the only checked recipient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-selected.png)

Return to **M → Documents**. Our new row starts with the template number, **25**, followed by the report name. Check **Created** if more than one copy has the same description.

![Document Manager with a row named 25-Practice address check and its creation time](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-filed.png)

Click the description to open the filed PDF. Compare the name and address on the page with the patient you selected. The PDF viewer can look different in another browser.

![Single-page PDF reopened from Documents with the training clinic letterhead and Jo’s address](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-pdf.png)

If the list has a different description later, see [how a document can be renamed](Tip-rename-document).

## Compose a Rich Text Letter

Open **eForms → +** and choose the letter. Enter the recipient and purpose. Insert only relevant patient details. Check the dates and source values for any imported results, prescriptions, allergies or measurements. Remove unrelated material and check that copied text is still accurate.

Try typing **Letter** in **Search** on the template list. Click **Rich Text Letter**.

![Add eForm filtered to the Rich Text Letter template for Jo](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-picker.png)

Save the form, reopen it and inspect the PDF rather than relying on text size in the editor. Confirm all intended enclosures are present and readable. A saved letter, generated PDF and delivery record are separate checks. Use [fax status](Fax-setup-and-delivery) for an outgoing fax.

![Rich Text Letter editor with a formatting toolbar and patient information controls at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rich-letter.png)

*Check the inserted information in the letter body before saving. An empty editor is shown here.*

Select a layout from the template list. Here’s the patient layout with **Practice letter for Jo** entered as the subject at the bottom. When you save this eForm, look for the subject in [Current eForms](Forms-and-eForms#which-copy-did-i-save).

![Rich Text Letter showing Jo’s address in the writing area and the subject below it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-patient-layout.png)

## Replace a template as a reporting administrator

From **Choose Letter**, click **Manage**. If **No Reports Loaded** appears in the chooser, look at the available files in **Manage Letters**. In our training installation all the original entries had a yellow **Needs replacement** label.

![Manage Letters with Download the starter template and Needs replacement on older entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-legacy-library.png)

- In **Manage Letters**, choose **Download the starter template**. Work in UTF-8 HTML using the approved placeholders. Test a patient with and without a future appointment so both conditional paragraphs can be checked.
- Use supported formatting and an embedded logo. External images, scripts, interactive controls and linked stylesheets are unsuitable for this template engine. Preview representative long names and multiline addresses.
- A historical `.jrxml` template marked **Needs replacement** can be downloaded for reference. Rebuild it using the starter, test it and approve the replacement. The legacy item cannot be selected to generate new letters.
- After a validation error, correct the named issue and verify the list before uploading again. Keep an approved copy and a record of the version in use.

### Try the starter on a training copy

Expand **Placeholders you can use** below the starter link. These are the names CARLOS recognises when it builds the letter. Keep the braces and spelling intact.

![Expanded placeholder list below Download the starter template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-field-list.png)

Download the starter, edit the wording in an HTML editor and save a separate file. We used **practice-copy.html**. Choose the file, type **Practice address check** in **Report Name** and click **Upload**. Staff will see the report name in the chooser.

![The practice HTML file and its report name entered above Upload](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-html-upload.png)

Reopen **Manage**. Look at the end of the new row. The HTML copy has a **Preview** button. The older rows still say **Needs replacement**. Open the preview before trying the letter on a [fictional record](#where-did-my-letter-go).

![New practice template with Preview in the row below the older templates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-letter-preview-available.png)

[Template authoring reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/patient-letter-templates.md) · [Form library](Form-template-management) · [Contacts](Patient-contact-and-follow-up)

## More illustrated guides

- [Reuse a letter and find the version that printed](Letter-templates-and-printing)
- [Where did that address on my letter come from?](Tip-letter-address)
- [Why is the signature missing from my PDF?](Tip-missing-signature)
- [Use a stamp or a drawing area on a form](eForm-signatures)
