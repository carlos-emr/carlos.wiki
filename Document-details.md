# Change a document’s description or replace its file

[Documents](Documents-and-faxes) / [Description shortcuts](Document-description-templates)

Open **Master Record → Documents**. Find the row by its date and description. Clicking the description opens the file. **Edit** on the same row opens the details about it.

![Single document and its row actions](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-single-document-and-its-row-actions.png)

## Only the title needs changing

Compare **Description** near the top with **File Name** about halfway down the window. In this example a generated letter got its description from the template. We can give it a title that will be easier to find later.

![Edit Document showing the generated description 25-Practice address check and the PDF filename](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-document-generated-name.png)

[See the same document after a change of description](Tip-rename-document).

Change **Description**. The document type and observation date have separate fields. **File Name** identifies the stored file. The **File** row further down the window is where you can choose a replacement. Leave the file chooser empty. Click **Update**. When the edit window closes, find the row under its new description. If you changed the type as well, check the type filter.

Open the description to see the PDF again. The saved title lives in the document list. Changing it leaves the wording printed inside the PDF alone.

![File row labelled blank to keep file with the Update button at the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-file-row-labelled-blank-to-keep-file-with.png)

## The PDF itself needs replacing

On installations with file replacement enabled, **Edit** also has a **File** field. Choosing a file here and clicking **Update** changes which file the existing entry opens. For a simple training example, replace a one-page sample with a three-page sample. The row should still have its original patient and description. Open it and look at the page count and the last page.

The replacement changes what the normal viewer serves. If you need two entries in the list, [Add Document](Documents-and-faxes) creates a separate record. [Annotation](Annotate-a-document) creates a marked copy.

![New PDF chosen in the same editor before Update](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-new-pdf-chosen-in-the-same-editor-before.png)

![Three pages available in the viewer after the replacement PDF was saved](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-three-pages-available-in-the-viewer-after-the.png)

## Where’s the file chooser?

The clinic setting `ALLOW_UPDATE_DOCUMENT_CONTENT` controls whether file replacement is available. An editor with only the details fields can still update a description. [Document display settings](Chart-display-and-ChartSpace) control how the record appears in the eChart.

[Combine two files](Combine-and-refile-documents) · [Find a fax](Fax-setup-and-delivery)
