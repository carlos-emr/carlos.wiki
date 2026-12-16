# Try an older eForm on a CARLOS training chart

[Install a form](Install-and-update-eForms) / [Customization handbook](Customization-handbook)

**Try it in a practice clinic.** [Open the same older-style form in two libraries and compare the saved answers](Demo-older-form).

Start with the imported version before changing its layout. A blank preview tells you what the template looks like. A saved entry tells you which information came back.

## Try the same form twice

Use two fictional charts with different names, birth dates and addresses. Start a new form from each. If exactly the same text appears in both, look for a default value, a printed label on the background or a missing [field tag](eForm-automatic-fields).

![Jo’s first page with Paper selected and an example date entered](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-jo-s-first-page-with-paper-selected-and.png)

![Imported copy with the second training patient’s own name and birth date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-imported-copy-with-the-second-training-patient-s.png)

## Leave something easy to recognize

Enter a short distinctive phrase, a line break, a tick and a date. Use an ordinary test mark if the form has a drawing pad. Give the copy a distinctive subject. Save, close and reopen it from **Current eForms**.

![Office contact and extension on the second page with the subject at the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-office-contact-and-extension-on-the-second-page.png)

| If you see this | Look here |
| --- | --- |
| Two boxes change together | Field names and grouped controls. |
| An empty picture icon | The image filename and the files included in the ZIP. |
| A choice resets when reopened | The saved field, its name and the form’s startup script. |
| Everything moved after conversion | Reopen the original in the [source editor](eForm-editor-choice). A visual conversion can rebuild the layout without preserving custom behaviour. |
| A button works on the screen but disappears on paper | Compare the editor toolbar, printable page and the generated PDF. The toolbar is usually excluded. |

On the patient toolbar **Download** saved the form as well as generating the PDF. We found the copy under **Current eForms**. To repeat this example, put `104` in the extension on page two, give the form a distinctive subject and use **Download** once. Check the list before trying again. A second new form can have the very same name and subject.

![The saved contact and extension on reopening the patient copy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-saved-contact-and-extension-on-reopening-the.png)

![Different office contact and extension on the second installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-different-office-contact-and-extension-on-the-second.png)

## Compare the output

Check the same phrase and marks in the saved instance, the PDF and the fax preview where available. If a form has a custom calculation, compare its display with a known fictional test case from the template maintainer. The presence of a number alone can’t verify the calculation.

Some templates can create a document, message or tickler on submission. In a disconnected training copy, look at those lists too. Report problems with the template version, browser, control label and fictional example.

![West desk copy in the second training patient’s Current eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-west-desk-copy-in-the-second-training-patient.png)

[Get help](Help-and-support) · [Keep a reusable package](eForm-package)
