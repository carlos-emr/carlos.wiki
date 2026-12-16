# Forms and eForms

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Clinical staff and doctors](Clinical-staff)

Opening an eForm from a patient chart can fill some fields from that chart. Saving creates a chart entry; printing or opening its PDF shows the pages someone would receive. These are different views of the same work, and checking the PDF can reveal a page break or carried-forward detail that is easy to miss in the editor.

## Open and save a form

![Current eForms with no saved entries and links to Add eForm and Deleted eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/patient-forms.png)

*Check the patient and group filter. An empty list of saved patient forms can appear even when templates are available.*

1. Open **Master Record → Current eForms**. Search the patient’s forms first, including any relevant group. Open a saved entry if you are continuing existing work.
2. To begin a new form, choose **Add eForm**. Search the template list, check its description and select its name.
3. Verify prefilled patient and provider details against the chart. Enter the remaining information and save once. Return to **Current eForms** and reopen the saved entry to check the contents.

![Add eForm picker with Search, template names, additional information and modified dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/choose-template.png)

*Use Add eForm for a new entry. Look for the clinic-approved template and check its description and version.*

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
