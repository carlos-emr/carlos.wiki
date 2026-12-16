# Fill an eForm field from the chart

[Visual editor](Visual-eForm-editor) / [PDF import](Import-a-blank-PDF)

A printed label, a field name and a chart tag do different jobs. The label “Birth date” tells the reader what goes here. A field name identifies the box when CARLOS saves this form. The **oscarDB** tag supplies a value from the record.

Try the [two-page sample](Import-a-blank-PDF). In **Review fields**, compare `pdf_patient_name` on page one with `pdf_patient_name_2` on page two. Both can use `patient_name`. Their different names keep the editable boxes separate. We left **Address** on **No tag**. It stayed blank even though Jo had an address in the Master Record.

![Form field names and chart tags beside the second page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-second-page-of-the-practice-form-in-the.png)

## One date in three boxes

If the background has a separate box for year, month and day, try these choices in the tag list when available.

| Printed box | Tag | For a fictional birth date of 15 January 1990 |
| --- | --- | --- |
| YYYY | `dob_year` | 1990 |
| MM | `dob_month` | 01 |
| DD | `dob_day` | 15 |

Choose one tag per box. The full-date calendar disappears from a field tagged for just one part of the date. If the form has one wide date box, look at the complete-date choices and compare their formatting with the background.

## A field was missed

On an imported page, **Detect missing fields** looks for places where you could put another control. **Auto-tag untagged fields** works with fields already on the page and offers tags for those without one. It leaves existing assignments in place.

Generated names from PDF import need to be unique, start with `pdf_` and fit within 30 characters including suffixes. If a shortened name loses the part identifying a relative or an expiry date, use the surrounding label to choose a tag manually. Leave it empty if there’s no suitable match.

![The printed heading excluded and the name and birth date fields selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-unwanted-heading-and-duplicate-box-suggestions-cleared-on.png)

## See what fills in

Save the template, then open a new instance on a fictional chart with a known date. Compare the three boxes with the Master Record. Repeat with another fictional chart. If the same name appears on both, check the page background and any default text as well as the tag.

![Chart values on Jo’s new form with an untagged address line left blank](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-chart-values-on-jo-s-new-form-with.png)

![Name and birth date filled independently on the second page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-name-and-birth-date-filled-independently-on-the.png)

[Find a saved copy](Tip-saved-eform) · [Check the PDF](eForm-print-checks)
