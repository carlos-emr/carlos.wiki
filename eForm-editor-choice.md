# Why does the pencil sometimes open HTML?

[Manage eForms](Form-template-management) / [Visual editor](Visual-eForm-editor)

Open **Administration → Forms/eForms → Manage eForms** and find the exact library row. Look along that row for the pencil and any extra editor link. CARLOS chooses an editor according to how the template was built and whether it has since changed.

| What’s on the row | What to expect |
| --- | --- |
| The pencil opens the Visual eForm Editor | CARLOS recognizes the saved visual layout. You can move and edit the controls. |
| The pencil opens HTML and there’s an **Open in Visual eForm Editor** link | The extra link offers conversion. Read the warning before continuing. |
| Only the HTML editor is offered | The template has no recognized visual layout. This is common with hand-written forms. |

![Pencil and export actions beside the saved Copy request training template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-pencil-and-export-actions-beside-the-saved-copy.png)

## Why did it change after an edit?

The visual editor saves information about the layout with the template. If the HTML changes outside that editor, the saved description can be out of date. The next time you click the pencil CARLOS can open the source instead.

![Visual editor reopened from the pencil with the library template number at the top](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-visual-editor-reopened-from-the-pencil-with-the.png)

![Finalize showing Update Eform and the option to save a new template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-finalize-showing-update-eform-and-the-option-to.png)

![Visual editor loaded inside Manage eForms for a template made with the visual tools](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-visual-editor-loaded-inside-manage-eforms-for-a.png)

## What does conversion keep?

The visual editor rebuilds a layout from controls it understands. The conversion warning matters if the form has scripts, special formatting or a custom calculation. Keep an [exported copy](eForm-package) and try the conversion on a separate training template. Compare the original and converted version in the chart, after saving, and in a PDF preview.

An imported form can remain in the HTML editor. A new version can also start from a [blank PDF](Import-a-blank-PDF). Neither route requires changing another patient’s saved form.

![HTML source editor and form details for the same training template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-html-source-editor-and-form-details-for-the.png)

## No pencil at all?

[Library permissions](Form-template-management) cover editing shared templates. Permission to fill in a chart form is separate. The administration panel can open an editor inside the panel. In a stand-alone library window the same pencil can use the current tab.
