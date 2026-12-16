# Mark up a PDF and keep the original

[Home](Home) / [Clinical staff](Clinical-staff) / [Documents](Documents-and-faxes)

**Which row should I open?** [Compare the original, a saved highlight and a second edit on page two](Demo-annotated-copy).

Use **Annotate** when the chart should retain both the source PDF and a marked copy. You need document write permission. A signature requires your own configured provider stamp. Faxing also needs fax permission and an active account.

> **Highlighting does not redact text.** The original content can remain readable underneath. For disclosure, use the clinic's approved redaction and verification process.

## Make a separate copy

In the **Inbox** document viewer, open the matched PDF and look for **Annotate**. Selecting a description in the patient’s document list may instead open the browser’s PDF reader. Return to the CARLOS document viewer for the annotation tools.

![Fictional visit summary in the document viewer with Annotate on the toolbar and the linked patient on the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/summary-view.png)

*Compare the original document with the chart beside it. This is the same example used in [Add one PDF](Documents-and-faxes#add-one-pdf-from-the-chart).*

1. Open the PDF in the CARLOS viewer. Check identity, document title, date, orientation and page count. Choose **Annotate** and wait for all required page images to load.
2. Select a colour and a tool such as **Highlight**, **Draw freehand lines** or **Add text (T)**. Use **Remove mark** and select an unwanted mark to remove it. Keep text away from page edges.
3. **Add date** uses the workstation's calendar. Check it before saving. **Add signature stamp** places a box. The saved output uses the provider stamp, so inspect the finished copy.
4. Choose **Save as new document**. Wait for confirmation and the new number. Choose **Open the saved copy** and check each marked page, including text, dates, signature placement and orientation. Confirm both items in the chart.
5. For a fax, **Save & Continue to Fax** saves the copy and opens the cover step. Review the whole preview, patient, recipient and full destination number. The directory may suggest both pharmacies and specialists. Cancelling the unsent cover leaves the saved document in the chart.

![Annotation tools with a yellow highlight, a black training note and two marks ready to save](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/marked-copy.png)

*Review the mark count and text contrast. Choose Save as new document to file a separate copy without starting a fax.*

![Saved as a new document confirmation with a new document number and Open the saved copy link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/saved-copy.png)

*The new number identifies the copy. If confirmation is lost, check the chart before trying to save again.*

<details>
<summary>Show the reopened marked PDF</summary>

![Reopened PDF showing the saved highlight and note on the same fictional visit summary](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/reopen-copy.png)

*Check the saved output itself. Confirm that the original is still available separately.*

</details>

## If the viewer stops

| Message or symptom | Safe next step |
| --- | --- |
| Changed source or missing page | Reopen the latest source and inspect it before marking it again. Stop if a required page still fails. |
| Clipped text or unsupported character | Adjust placement or wording while preserving meaning. Inspect the saved rendering. |
| Signature missing | Check the provider and stamp setup. Never substitute another person's stamp. |
| Save outcome unclear | Leave the viewer open and inspect the patient's list for a new document number before making another copy. |
| Fax outcome unclear | Check [Manage Faxes](Fax-setup-and-delivery) before another attempt. |

[Record requests](Patient-record-requests) · [PDF operator checks](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/annotated-document-operator-checklist.md)
