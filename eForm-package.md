# Export an eForm package and test the import

[Customization handbook](Customization-handbook) / [Install an eForm](Install-and-update-eForms)

If you’re moving a template to another CARLOS installation, start in **Manage eForms**. A PDF made from a patient’s completed form is an output for that record. The library export gives you the reusable definition.

## Make the package

1. Open **Administration → Forms/eForms → Manage eForms**. Find the exact version by name and description.
2. Use the export link on its row. Keep the downloaded ZIP together. Record the template name and version alongside it.
3. Inspect the archive list. A packaged eForm can include an HTML file, `eform.properties` and images. Look for each locally referenced background or logo. Check separately for files supplied by the original installation.

For [Copy request](Import-a-blank-PDF), the download contained four files in one folder. There was one HTML file, one properties file and one PNG for each of the two page backgrounds. The generated PNG names were long. We checked them against the names in the file instead of renaming them.

![One Copy request template located with the search box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-library-filtered-to-the-training-template-by-name.png)

## Open the package on a clean training installation

Use **Import** in the destination library. Select the ZIP. Open the imported template from the chart of a fictional patient. A printer-friendly page can look fine on the source system and still have a missing logo on the second installation. That’s why this example uses a destination that didn’t already have the images.

![Destination library before the training form was added](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-destination-library-before-the-training-form-was-added.png)

![Copy request ZIP selected for import into the second installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-copy-request-zip-selected-for-import-into-the.png)

Type a distinctive comment, save and reopen the patient copy. Look for the same text, the image on the first page, the last background and any signature area. Generate a PDF and compare the page count and layout.

We exported the practice form from the Ontario training library and imported it into the BC training library. The form filled in a different fictional name. Both background images loaded. We typed **West desk** and **202** on page two, used **Download** and opened the saved copy from **Current eForms**. The extension was still there. This also gave us a [page break to investigate](eForm-print-checks).

![Both imported PNG backgrounds found by searching for pdf- in the image library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-both-imported-png-backgrounds-found-by-searching-for.png)

![Imported template available in a different fictional chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-imported-template-available-in-a-different-fictional-chart.png)

## What should travel with a shared form?

Keep the exported ZIP, its version, any separate dependencies and a short list of the expected fields and page count. Use only blank templates and assets the clinic can distribute. An instance from a chart can contain patient details.

![The second page reopened with West desk and extension 202 intact](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-second-page-reopened-with-west-desk-and.png)

[Image Library](eForm-images) · [Test an older template](Test-an-imported-eForm) · [Print checks](eForm-print-checks)
