# Reuse a letter and find the version that printed

[Letters](Letters-and-templates) / [Customization handbook](Customization-handbook)

For the **Generate Letters** menu on a master record, [compare the two filed versions of Desk memo 42](Demo-letter-change). The shared HTML template has its own manager.

Open a **Rich Text Letter** from the chart. The large writing area contains the current letter. The sidebar gives you tools for bringing in a starting layout, adding a closing and placing a signature.

![Rich Text Letter editor with the template list and insert buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-rich-text-letter-editor-with-the-template-list.png)

## Try a starter layout

Look for a clinic letter or patient letter template. The clinic version can include letterhead, a date, an addressee and closing text. The patient version addresses the letter to the person on the chart. The names available depend on the installed templates.

Try the same starter on two fictional records. Look at the address block and leave the common wording unchanged. A change made inside one open letter belongs to that letter. A reusable starter such as `patient_letter.rtl` is a shared template file.

![The patient letter starter using Jo’s address](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-patient-letter-starter-using-jo-s-address.png)

![The clinic letter starter on the same chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-clinic-letter-starter-on-the-same-chart.png)

## Keep the reusable wording separate

For a clinic-specific starter, use a separate copy of a working template. Keep patient-specific text out of the shared file. Retain its original field markers and save it with a distinct name. Have the library administrator install it alongside the other letter assets. Reopen the editor and compare a new letter with a previously saved one.

**Stamp** and **Closing Salutation** can both use the provider’s stored signature image. [Signature settings](eForm-signatures) explains where that image comes from.

![Rich Text Letter in the shared library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-rich-text-letter-in-the-shared-library.png)

## Which version did I print?

| Control | What happens |
| --- | --- |
| Toolbar **Print** | The browser prints the open writing area first. The sidebar stays out of the printout. CARLOS then handles the chart save. |
| **Print** on an unchanged letter | After printing, CARLOS can ask whether to save a copy. Cancel at that point skips the copy. It can’t recall a print job. |
| **Download** or the letter’s PDF button | The server needs a saved form record to produce the PDF. Check the saved entry in **Current eForms**. |

For a letter that was edited, the toolbar can save automatically after printing. If you’re unsure which copy went on file, reopen the entry and check the final line of text.

[Check the address](Tip-letter-address) · [Print a label](Print-labels-and-envelopes)
