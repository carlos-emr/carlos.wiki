# Twelve reports you can run in a practice clinic

[Home](Home) / [All topics](Contents)

What counts as one row? Sometimes it's a booking, sometimes a person and sometimes a group. Start with one record you can recognize and compare the screen with the report. Each example includes the template, its definition and a picture of the result.

[Download all twelve XML templates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-reports.zip) · [Choose one example](#choose-a-question) · [Built-in reports](#use-an-existing-report)

## Try one report

1. Use an isolated training installation. Download [Desk 01](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-01.xml), or unzip the collection. Open the XML as text and read the query. These examples contain read-only selections.
2. Open **Administration → Reports → Report by Template → Template Library**. Select **All Templates**. Search for **Desk 01**. If the full title is present, compare **View Template XML** and use the existing copy. Leave a different definition alone.
3. If the title is missing, choose **Add Template**, pick the XML file and click **Upload & Add** once.
4. If **Saved Successfully** appears, return to **Template Library** and check the full title and definition before running it.

> **Did the upload stop?** We saw **403 Forbidden** with a different XML file on both the Ontario and BC practice systems. A shorter search found an older report. That didn’t mean the upload succeeded. Check **All Templates** for the exact title, then try a few words from it. If you can’t confirm the new definition, leave the existing copies alone. [Check the message with your administrator](Tip-report-upload) and [try a built-in report](Demo-local-pair) while you wait.

![Add Template with desk-01.xml selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-cookbook-rep01upload.png)

![Saved Successfully after adding a template from the collection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-cookbook-rep06feedback.png)

![Template Library after adding the twelve examples](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-cookbook-allreports.png)

Select **Run Query**. Desk 01 has no extra fields. The cancelled booking in our test appears with a **C**. Open the [worked example](Bookings-by-date) for the column names and a comparison with Appointment History.

![Desk 01 with Run Query and View Template XML](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01run.png)

![The single December booking in the training data](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01out.png)

## Which records are included?

Our examples use **Jo Example-Robin** and **Ari Example-Brook**. The templates match either of those first names with either last name. These are name filters, so the same names on another chart can match too. Keep the templates off production systems.

Several examples look specifically at **December 2026**. Results reflect the records present when each example was run. Later exercises added documents and saved forms. The matching-details example also requires a complete birth date.

An empty result is useful. Check the name fields, date range and the rows required by the query. To practise with a different set of fictional names, review the XML and give the copy its own title before uploading.

## Choose a question

| What do you want to check? | One row represents |
| --- | --- |
| [01 · Which bookings appear on a date?](Bookings-by-date) | One appointment, including cancellations |
| [02 · How many charts and bookings does a provider have?](Count-bookings) | One provider |
| [03 · Which bookings have no matching form that day?](Report-form-check) | A booking selected by the example |
| [04 · Which documents match the description?](Report-document-search) | A chart document |
| [05 · How many form copies were saved?](Report-form-copies) | A template on one day |
| [06 · Which records share identifying details?](Report-possible-duplicates) | A name and birth-date group |
| [07 · Who has a provider on file?](Report-provider-list) | A provider or the unassigned group |
| [08 · Which contact fields are empty?](Report-contact-gaps) | A chart |
| [09 · Which ticklers match the search?](Report-tickler-search) | An assignee, service day and status |
| [10 · How often does a note match?](Report-note-matches) | A date and author |
| [11 · How many Ontario invoices are there?](Report-invoice-count) | A chart provider group |
| [12 · Which appointment statuses appear?](Report-appointment-mix) | A day and status |

## Use an existing report

For a ready-made screen, see [Age-Sex Report](Age-Sex-report), [Visit Report](Visit-report), [Provider Service Report](Provider-service-report), [provider activity](Activity-log-report) or [Disease Registry](Demo-registry). For an interactive count, try [the dashboard exercise](Demo-dashboard).

[Make a small Report by Template report](Create-a-report-template) · [Take a report into a spreadsheet](Report-exports) · [Read the definition behind a dashboard number](Dashboard-indicators)
