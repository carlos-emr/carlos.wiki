# Why doesn’t the Inbox count match my list?

In one test we used exactly the same range twice. With the service or observation dates, the list held **3 documents and 1 lab**. With received or created dates it held **1 document and 2 labs**. A change to the date setting can change both the list and the category counts.

[Quick tips](Quick-tips) / [Inbox controls](Inbox-controls)

Look at the provider and status first. A count of new items and a list set to **All** answer different questions.

1. Pick the same provider and category. Check whether **Specific Patients** is still selected.
2. Compare **New**, **Acknowledged** and the **Acknowledged today** toggle.
3. Check the date range, then click **Search**. Look at the total under the table as well as the rows on this page.

Here’s a [two-document example](Inbox-controls#try-the-same-list-with-and-without-dates). We set both dates to June 29 and left the other choices alone. Only one row remained.

![One matching document and one entry in the table after restricting the search to June 29](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-inbox-documents-one.png)

A report with an observation on 30 April and a received date of 1 May can land in different months. The clinic’s date setting can use service or observation dates, or received or created dates. Try a range covering both days.

If two rows have the same report identifier, check their versions. [View states by provider and version](Inbox-item-status).

![Expanded search with a specific patient and review status controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-expanded-search-with-a-specific-patient-and-review.png)

![Four items in the list with three documents and one lab in the category totals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-four-items-in-the-list-with-three-documents.png)
