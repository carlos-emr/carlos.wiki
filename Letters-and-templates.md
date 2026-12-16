# Generate a patient letter or compose one in the chart

[Home](Home) / [Clinical staff](Clinical-staff) / [Forms and eForms](Forms-and-eForms)

For standard correspondence use a clinic-approved template through **Generate Letters**. For a letter that needs individual clinical content, use the **Rich Text Letter** eForm if available. Confirm permission, recipient and preferred contact method before preparing either.

## Generate a standard letter

1. Check the Master Record and mailing address. Open **Print / Labels → Generate Letters** where offered. For a selection from a report, inspect the whole recipient list, including any rows selected on other pages.
2. Select the current template and intended patient or patients. Check the template name, signing provider and clinic details. Stop if no patient is selected or a template was retired since the screen opened.
3. Choose **Generate** once. This can create a filed patient document as well as a PDF. For a training run use a fictional patient. If the download is interrupted, check the document list before generating again.
4. Verify the address block, salutation, dates, pages, signature area and enclosures. For a batch, check the separation between recipients before printing or mailing.

## Compose a Rich Text Letter

Open **eForms → +** and choose the letter. Enter the recipient and purpose. Insert only relevant patient details. Review dates and source values for any imported results, prescriptions, allergies or measurements. Remove unrelated material and check that copied text is still accurate.

Save the form, reopen it and inspect the PDF rather than relying on text size in the editor. Confirm all intended enclosures are present and readable. A saved letter, generated PDF and delivery record are separate checks. Use [fax status](Fax-setup-and-delivery) for an outgoing fax.

![Rich Text Letter editor with a formatting toolbar and patient information controls at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rich-letter.png)

*Check the inserted information in the letter body before saving. An empty editor is shown here.*

## Replace a template as a reporting administrator

- In **Manage Letters**, choose **Download the starter template**. Work in UTF-8 HTML using the approved placeholders. Test a patient with and without a future appointment so both conditional paragraphs can be checked.
- Use supported formatting and an embedded logo. External images, scripts, interactive controls and linked stylesheets are unsuitable for this template engine. Preview representative long names and multiline addresses.
- A historical `.jrxml` template marked **Needs replacement** can be downloaded for reference. Rebuild it using the starter, test it and approve the replacement. The legacy item cannot be selected to generate new letters.
- After a validation error, correct the named issue and verify the list before uploading again. Keep an approved copy and a record of the version in use.

[Template authoring reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/patient-letter-templates.md) · [Form library](Form-template-management) · [Contacts](Patient-contact-and-follow-up)

## More illustrated guides

- [Reuse a letter and find the version that printed](Letter-templates-and-printing)
- [Where did that address on my letter come from?](Tip-letter-address)
- [Why is the signature missing from my PDF?](Tip-missing-signature)
- [Use a stamp or a drawing area on a form](eForm-signatures)
