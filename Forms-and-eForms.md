# Forms and eForms

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Clinical staff and doctors](Clinical-staff)

[Split a practice scan](Demo-scan) · [Save a slip and a PDF](Demo-desk-slips)

Click the **eForms** heading in the chart to see what’s on file. Click the **+** at the end of the very same bar to start a new copy. Jo has three saved copies of one template.

![The eForms heading with its plus above three saved items and dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-chart-saved-form-links.png)

[Compare a saved receipt and a PDF](Demo-receipt-check) · [Read a simulated fax queue](Demo-fax-status)

## Open and save a form

![Current eForms with no saved entries and links to Add eForm and Deleted eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/patient-forms.png)

*Check the patient and group filter. An empty list of saved patient forms can appear even when templates are available.*

1. Open **Master Record → Current eForms**. Search the patient’s forms first, including any relevant group. Open a saved entry if you are continuing existing work.
2. To begin a new form, choose **Add eForm**. Search the template list, check its description and select its name.
3. Verify prefilled patient and provider details against the chart. Enter the remaining information and save once. Return to **Current eForms** and reopen the saved entry to check the contents.

![Add eForm picker with Search, template names, additional information and modified dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/choose-template.png)

*Use Add eForm for a new entry. Look for the clinic-approved template and check its description and version.*

## Which copy did I save?

Open **Current eForms** for Jo. All three rows have the same name. Look one column to the right, under **Additional Information**. That’s where CARLOS put the subject.

![Jo’s Current eForms with three Copy request rows and different subjects under Additional Information](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-forms-three-copies.png)

We wanted the one with extension **104** in the subject. Type **104** into the table’s **Search** box. The count below the row tells you it matched one of the three.

![Search for 104 leaves the January office copy 104 entry and shows one of three results](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-forms-subject-match.png)

Click the blue form name. The first page of the [practice form](Test-an-imported-eForm) has the patient fields and the selected format. Scroll down to find the office copy.

![Reopened Copy request showing the name and address fields on page one](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-forms-first-page.png)

![Office copy on page two with Training desk and extension 104](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-forms-office-page.png)

Look at the subject at the bottom. That’s the **104** we found in the list. A number typed only in a box on the form may never appear in that column.

![January office copy 104 beside the Save, Print, Download and Close controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-forms-subject-before-close.png)

[Compare the PDF pages](eForm-print-checks) · [Choose a group](eForm-groups)

## See the output and delivery state

The print or PDF view shows the pages CARLOS generated from the saved form, including any signature area or page breaks. A saved form can exist without a printed copy or sent fax. If the clinic sends the output through its fax service, the fax status is another place to look for the delivery result.

Letters can also insert chart details into a template. The [template guide](Form-template-management) explains where an administrator finds the shared version; editing one patient’s saved form does not change that library entry.

## If a signature is missing

A signature-pad reference carried over from an older OSCAR19 installation may not render in CARLOS. Check the visible signature in the actual output. If a required signature is absent, stop before transmitting. Preserve the source document and ask the records lead and authorized signer to resolve it. Avoid assuming an imported record can reproduce every part of the original.

[Write a patient letter](Letters-and-templates) · [Verify a fax](Fax-setup-and-delivery) · [Report a rendering problem](Help-and-support)

## More illustrated guides

- [Where did my saved eForm go?](Tip-saved-eform)
- [How do I change my favourite eForms?](Tip-favourite-eforms)
- [My form looks right on screen. What about the PDF?](eForm-print-checks)
- [Put forms together in a group](eForm-groups)
- [Forms, templates and shortcuts](Customization-handbook)

## Related pages

[Documents and faxes](Documents-and-faxes) · [Clinic configuration](Clinic-configuration)

[Maintain forms and templates](Form-template-management)

## Working eForm examples

- [Build and test your first eForms](eForm-workshop)
- [Follow a reference from a blank slip to a filed PDF](Demo-desk-slips)
- [What to check in the CARLOS email window](Email-from-an-eForm)
- [Find and restore a deleted eForm](Recover-an-eForm)

## Manage documents and eForm templates

**Documents and faxes**

- [Change a document’s description or replace its file](Document-details)
- [Separate pages in Incoming Docs](Scan-and-separate)
- [Use the shortcuts in Incoming Docs](Fast-document-entry)
- [Combine two PDFs or send a copy back to a queue](Combine-and-refile-documents)
- [Mark up a PDF and keep the original](Annotate-a-document)
- [Put a description button on Incoming Docs](Document-description-templates)
- [What does a macro do in the document viewer?](Document-macros)
- [Print Notes and choose chart sections](Patient-record-requests)

**Letters and saved forms**

- [Reuse a letter and find the version that printed](Letter-templates-and-printing)
- [Choose which copies appear in the eChart](eForm-latest-only)
- [File an eForm as a chart document](eForm-to-documents)

**Build an eForm**

- [Why does the pencil sometimes open HTML?](eForm-editor-choice)
- [Make a simple form in the Visual eForm Editor](Visual-eForm-editor)
- [Turn a blank PDF into an eForm](Import-a-blank-PDF)
- [Build a small eForm from an empty file](Build-a-small-eForm)
- [Where did the form background go?](eForm-images)
- [Use a stamp or a drawing area on a form](eForm-signatures)

**Fields and output**

- [Fill an eForm field from the chart](eForm-automatic-fields)
- [What connects a field to its saved value?](eForm-field-names)
- [Show a dated measurement on an eForm](eForm-measurements)
- [Bring a value over from a different eForm](eForm-linked-values)
- [Track down a blank or unexpected field](eForm-troubleshooting)

**Template library**

- [Install a ZIP or update a library form](Install-and-update-eForms)
- [Export an eForm package and test the import](eForm-package)
- [Replace a template without losing track of older copies](eForm-library-maintenance)

## Find a document or a saved form

- [Add Document, Add Link or Add HTML?](Document-entry-choices)
