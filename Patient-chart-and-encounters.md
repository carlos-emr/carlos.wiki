# Find a note and use the eChart editor

[Home](Home) / [Clinical staff](Clinical-staff) / [M, E and Rx](Patient-visit-walkthrough)

Open **E** on the intended appointment or **E-Chart** from the Master Record. Confirm the banner, patient identifiers, appointment date, responsible provider and encounter context. If a different layout opens, see [ChartSpace and personal settings](Chart-display-and-ChartSpace).

## Read the chart

The cumulative patient profile (CPP) is the summary across the top. Notes run down the middle. The coloured headings on either side open other parts of the chart. Click the patient’s name to open the Master Record. If a list looks short, expand the folders or check your [display settings](Chart-display-and-ChartSpace).

![eChart with the patient banner above clinical summaries, encounter editor and chart links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/chart.png)

*The editor sits between two sets of chart links. · Beta11 demo*

## Looking for an older note?

Open **Filter** just above the notes. Under **Providers**, select the author, or use **Role** to narrow the list by role. **Sort** changes the order. **Encounter Date Desc** puts the most recent encounter dates first. **Issues** narrows the list to notes filed under those headings.

![Close-up of Providers, Role, Sort and Issues in the note filter with Hide and Reset Filter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/filter-cards.png)

*Hide applies your choices and folds up the panel. Reset Filter clears them.*

<details>
<summary>Show the filter in the full chart</summary>

![Open Filter panel in the middle of the eChart directly above the note editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/notes-filter.png)

</details>

Still missing an older entry? **Load All Notes** fetches the remaining notes. **Expand All Loaded Notes** opens the ones already on the page.

## Write and save

The empty text area is for a new entry. **Edit** on an existing note opens that entry in place. If CARLOS has restored some text after an interruption, [find the active editor](Note-locks-and-recovery).

Below the text you’ll find **Encounter Date**, **Enc Type** and **Assign Issues**. With the timer enabled, clicking it can insert start, end and elapsed time in the note.

![Fictional encounter text in the central eChart editor with the patient banner and signing controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/note-editor.png)

*This note is being edited. Confirm the encounter date and patient before choosing a save or sign action.*

![eChart toolbar with timer, save and sign icons, printer and buttons for browsing, loading or expanding notes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/editor-controls.png)

*Hover over a small icon to see its label. The printer at the far right opens [Print Notes](Patient-record-requests).*

| Action | What to verify |
| --- | --- |
| Automatic draft | Recovery text may be available after interruption. Check the stored encounter separately before relying on it. |
| **Save** | Reopen the saved unsigned note. Verify date, text and issues before further editing. |
| **Sign & Save** | The chart can close. Verify the signature, author and revision on the intended note. |
| **Sign Save & Bill** | Check the signed note and the billing screen separately. Review the actual bill before recording a completed billing action. |

## What changed after saving?

A signed note shows a signature line and a number beside **Rev**. [See the same entry at Rev 1 and Rev 2](Chart-corrections). If a line arrived from the Vitals window, you can also [find the measurement in its own history](Measurement-history).

[Medications and allergies](Medications-and-allergies) · [Measurements](Preventive-care-and-measurements) · [Forms](Forms-and-eForms) · [Tickler Manager](Follow-up-and-team-coverage)

## More illustrated guides

- [What do the little buttons in the eChart do?](eChart-controls)
- [Insert reusable text with Quick Open](Encounter-templates)
- [Why does my chart look different from my colleague’s?](Tip-different-chart)

## Read or arrange existing entries

- [Find and print one encounter note](Browse-notes)
- [Put a chart summary in the order you want](Chart-summary-items)
- [Put a linked message into the chart editor](Message-to-chart)
- [Read a flowsheet and preview a selection](Health-Tracker)
- [Find a registry entry and read its history](Disease-Registry)
