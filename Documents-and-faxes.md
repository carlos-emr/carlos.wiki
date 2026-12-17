# Documents and faxes

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Office staff](Office-staff)

**Working on a practice file?** [Compare Add Document, Add Link and Add HTML](Document-entry-choices) · [Check a filtered list](Demo-document-filters) · [See a page rotate](Demo-page-preview)

An incoming document can sit unmatched in the Inbox or be filed to a patient chart. An outgoing fax starts from the document or form being sent and has its own queue entry. Looking at the chart tells you where the file was stored; looking at the fax status tells you what happened to the send attempt.

## Find and file an incoming document

From **Inbox**, choose **Incoming Docs** or **Pending Docs** to locate an existing item. For new files choose **Doc Upload**. In **Add Multiple Documents** check **Send to Queue** and **Send to Provider** before selecting the files and choosing **Upload File**. Find the new item in the intended queue. Inspect the patient match, pages, date and type. An unmatched item stays in the intake view until a patient is selected. When a document is filed, the chart or assigned Inbox provides another way to find it. The document category and provider or queue fields make it easier to locate from those views later.

![Add Multiple Documents showing separate queue and provider selectors above the file chooser](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/intake.png)

*Confirm routing before uploading. · Beta11 demo*

## Find a file in a patient's chart

Open **Master Record → Documents**. Confirm the patient banner, check the list filters and look for an existing entry before uploading. The document list and the shared Inbox serve different purposes.

![Document Manager listing a fictional patient’s documents with descriptions, creators and observation dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/documents.png)

*Open the description to read the file. A document row alone cannot confirm the pages were filed under the correct patient.*

### Add one PDF from the chart

1. Select **Add Document** for the intended patient. Check the type, description, observation date and any required classification or program access.
2. Select the file under **Select Document**. Confirm its name and contents. Choose **Add** once.
3. Find the new entry by description and date. Reopen the PDF and check every page. If the result is unclear, look in the same chart before trying to add it again.

![Add Document with a fictional visit summary selected, type, description and observation date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/upload-summary.png)

*Choose the correct type and a useful description. Check the observation date against the source document. The file is selected here and has yet to be added.*

<details>
<summary>Show the document list after adding the file</summary>

![Freshly uploaded fictional visit summary at the top of the patient’s document list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/summary-list.png)

*The new entry appears with its creator and dates. Check its contents before routing it.*

</details>

## Check the pages before routing

Compare the patient identifiers on each page with the chart. Look for a second patient in the same scan, an upside-down page, clipped text or missing pages. If identities differ, stop and use the clinic’s intake and privacy process. After filing, reopen the item in the intended chart. Check the date, document type, page count, readability and reviewing provider. For a mark-up, follow [Annotate a document](Annotate-a-document) and inspect the saved copy before attaching it to a letter or referral.

## Preview and check a fax

The outgoing fax view lets you choose a document or copy and a destination. Its preview shows the pages that will leave CARLOS. Submitting the fax records an attempt, but it does not prove delivery. Staff with fax-status permission can open **Administration → Faxes → Manage Faxes** to see the queue and its sent, waiting, or failed states. If that link is absent from your account, your clinic’s fax administrator can check the attempt before anyone resends it.

For a patient’s requested chart copy, [Print Notes and chart sections](Patient-record-requests) explains **Print Notes** and where to find other material. [Referrals and consultations](Referrals-and-consultations) shows where an outgoing request and a later report appear.

[Mark up a PDF and keep the original](Annotate-a-document) · [Trace a queued or failed fax](Fax-setup-and-delivery) · [Review an ambiguous destination](Phone-and-fax-review)

## More illustrated guides

- [Change a document’s description or replace its file](Document-details)
- [Can I change a document description without uploading it again?](Tip-rename-document)
- [Put a description button on Incoming Docs](Document-description-templates)
- [Combine two PDFs or send a copy back to a queue](Combine-and-refile-documents)

## Related pages

[Forms and eForms](Forms-and-eForms) · [Messages, tasks, and reminders](Messages-and-ticklers)

[Print Notes and chart sections](Patient-record-requests)

## Try these filing tasks

- [Take the middle sheet out of a three-page scan](Demo-scan)
- [Separate pages in Incoming Docs](Scan-and-separate)
- [Use the shortcuts in Incoming Docs](Fast-document-entry)
- [What does a macro do in the document viewer?](Document-macros)
- [File an eForm as a chart document](eForm-to-documents)

[Where will a PDF appear?](Document-destination) · [Send one practice PDF and reopen it from a second account](Demo-document-handoff)
