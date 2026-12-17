# Run a report from the Template Library

[Home](Home) / [Reporting](Reporting-and-data-quality) / [Clinic administration](Clinic-administration)

[Search for a title and export the two rows](Demo-template-search) · [Check an upload that stopped](Tip-report-upload) · [Run a query without installing a template](Demo-local-pair)

A colleague gives you the name of a report. Where do you type it? Open **Administration → Reports → Report by Template**. Use the **Search** box above the list. If the name doesn’t turn up, change **Group** to **All Templates** and try again.

![Template Library with Group set to All Templates, a Search field and one local test report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/templates.png)

*Local Test – Provider Roster was added to this training clinic. Your list will depend on the templates installed.*

## From the name to the results

Click the template name. This opens its description and any fields the template asks you to fill in. Our example has no extra fields, so **Run Query** is the only button under **Step 1**.

![Provider Roster template with the Run Query button and links to its definition](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rbt-config.png)

*You can run this report without opening the template editor.*

Click **Run Query**. Our sample returned 24 rows. The first few are shown below. The headings come from the template, so a different report will have different columns.

![Report results showing fictional provider numbers, names, types and status in a searchable table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rbt-results.png)

*Search now filters the rows in the report. In the library it searched report names and descriptions.*

Use **Show** to change the number of rows on a page. At the bottom, **Show/Hide Query** exposes the definition used for this result. **Template Library** takes you back to the list.

Type a word from one of the rows in **Search**. We tried `receptionist`. See the count below the result? One row remains out of the original 24. Clear the search to bring them all back.

![Results filtered to receptionist with one row, a count of 24 original entries and export buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rbt-filter.png)

*The buttons below the table include Print, Export to CSV and Export to XLSX.*

## Organize the list

Open **Template Groups**. Enter a **Group Name** and choose **Add Group**. If this page is empty, you can still have templates in **All Templates**. That’s exactly what you’re seeing in this example.

![Template Groups page with a Group Name box, Add Group and no groups yet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/template-groups.png)

*The group list and the template list are separate.*

## Add a template

**Add Template** opens the file picker. Select a reviewed report template in XML format and click **Upload & Add**. A report definition can query clinic data. Use a template whose query and output columns your administrator has reviewed. Look for its name and description in **Template Library**.

![Add Template file chooser with Upload and Add button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/template-upload.png)

*This screen imports the report definition. It doesn’t import patient records.*

For an existing template, **View Template XML**, **Edit Template** and **Delete Template** appear beneath the run button when available. The [Demographic Report Tool](Reporting-and-data-quality) has its own saved searches.

[Day sheet report](Day-sheet-report) · [Program activity](Clinical-programs-and-waitlists) · [Privacy and audit](Privacy-and-audit)

**Check that the title really appeared.** On both practice installations a repeat upload returned **403 Forbidden**. A shorter search found an older report with a similar name. [Compare the two searches](Tip-report-upload#what-we-saw-on-two-practice-copies) before attempting another upload.

## More illustrated guides

- [Make a small Report by Template report](Create-a-report-template)
- [Take a report into a spreadsheet](Report-exports)
- [Save a group of patients from a report](Patient-sets)

## Try a downloadable report

- [Twelve reports you can run in a practice clinic](Report-cookbook)
- [Which bookings fall in December?](Bookings-by-date)
- [Count saved copies of one eForm](Report-form-copies)
- [Find blank phone or email fields](Report-contact-gaps)
