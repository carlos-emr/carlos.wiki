# Run a report and explain the total

[Home](Home) / [Clinic administration](Clinic-administration) / [Prevention reminders and reports](Recall-and-annual-review)

**New to reports?** Open **Report** above the day sheet. That opens the **Report List**. For [the two-person exercise](Demo-local-pair), choose **Demographic Report Tool**. For the [template library](Demo-template-search), start in **Administration** instead.

![Report on the schedule menu](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-reporting-and-data-quality-navtoreport.png)

![Report List under the main menu with the Demographic Report Tool link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-reporting-and-data-quality-bucketreport.png)

[Try the dashboard](Demo-dashboard) · [Check a row count](Tip-report-counts)

Turn the question into something the team can check. “How many patients were seen last month?” needs a definition of a completed visit, the sites and providers included, the date field being counted and whether two visits by one person count once or twice.

If you already have the name of a report, try the [Template Library](Report-by-template). For a list of appointments, open the [day sheet report](Day-sheet-report). Ontario [invoice and payment reports](Ontario-billing-reports) and [BC billing reports](BC-billing-reports) have separate menus.

[Compare a saved set with a new query](Demo-saved-set) · [Find an omitted attachment](Demo-transfer-inventory)

## Run and repeat a demographic search

![Report List with Day Sheet, Demographic Report Tool and Program Activity and Waitlist Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/reportindex.png)

*The available reports depend on your account. · Beta11 demo*

1. From the schedule choose **Report → Demographic Report Tool**. Select only the columns needed for the task. Limit the population using the available criteria. Start with a small training group.
2. Choose **Run Query**. Compare a record you expect to find and a similar one that should be excluded. Look for duplicate rows before using the count.
3. To repeat the selection later, enter a meaningful name and choose **Save Query**. Avoid patient details in the name. Choose the saved entry, use **Load Query**, review the restored columns and conditions, then **Run Query**. The results can change as the underlying records change.
4. **Run Query And Save to Patient Set** creates a separate working set. Confirm the intended scope and who will maintain it before using that action. Review saved searches via **manage** before retiring any entry with **Delete Selected**.

![Demographic Report Tool with output columns at left and selection criteria at right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/demoreport.png)

*Review the columns and filters before running a saved query. · Beta11 demo*

<details>
<summary>Show a saved demographic query</summary>

![Demographic Report Tool with a saved local query name and checkboxes for the output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/query-start.png)

*The box beside Load Query is for a saved selection. The field list on the left controls which columns you get.*

</details>

### Try a report with two known records

We wanted a list containing just Jo and Ari. In **Search For**, we ticked three boxes. **Demographic #**, **Last Name** and **First Name** are the three columns we want to read.

![First three Search For checkboxes selected in the Demographic Report Tool](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-output-fields.png)

Further down, **Demographic ID(s)** takes the record numbers. We entered `3017,3059`, then clicked **Run Query**. The heading under the controls reads **Search Returned 2 Results**. **Desk practice** is an example name typed into the patient set box after the run.

![Two numbers in Demographic IDs beside Run Query and an example set name below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-id-criteria.png)

Here are the two rows. Check the number next to each name against the [Master Record](Patient-registration). If you try this on another training installation, use the numbers from your own two fictional records.

![Results with Jo Example-Robin under 3017 and Ari Example-Brook under 3059](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-two-rows.png)

[Save the conditions or the list of people](Tip-query-or-set) · [Where a set name can be shortened](Patient-sets)

## Investigate a difference

| Observation | Compare |
| --- | --- |
| More visits than expected | Count patients and encounters separately. Look for duplicate bookings, separate sites, cancelled or rescheduled visits. |
| A patient is absent | Check active status, assigned provider, date boundaries and the source field used by the report. |
| A count changes between runs | Record the run time, build, template name, version and filters. Look for corrections or incoming data since the first run. |
| Totals disagree with a payment file | Check reporting period, reversals, adjustment signs and warnings about excluded amounts. See [BC](BC-billing) and [Ontario](Ontario-billing). |

For a reusable clinic template, open [Report by Template](Report-by-template) and review its own parameters. Ask the report owner to check the selection logic against the same fictional examples. **Query by Example** needs an approved, separate read-only reporting account. Ask the operator to verify the [reporting configuration](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/query-by-example-least-privilege.md) before enabling it.

## Keep an export usable and private

BC billing CSV files use UTF-8. Import with a CSV reader that understands quoted fields and embedded newlines. Preserve leading zeros in identifiers and any intentional guard tabs on text. Dx Research Excel exports store values as text. Keep the original intact and do analysis on an approved copy. Check warnings and totals before distributing results through the clinic’s authorized channel. Apply the clinic’s retention rules to downloads and printouts.

[Spreadsheet format details](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/spreadsheet-exports.md) · [Privacy and audit](Privacy-and-audit) · [Data transfers](Data-import-and-export)

## More illustrated guides

- [Save a group of patients from a report](Patient-sets)
- [Is a saved query the same as a patient set?](Tip-query-or-set)
- [Take a report into a spreadsheet](Report-exports)
- [Make a small Report by Template report](Create-a-report-template)

## Choose a worked report

- [Twelve reports you can run in a practice clinic](Report-cookbook)
- [Read the Age-Sex Report and check one age band](Age-Sex-report)
- [Read the two sets of columns on a Visit Report](Visit-report)
- [Export a Provider Service Report by month](Provider-service-report)
- [Find the same three codes in the chart and the registry report](Demo-registry)
- [Take a dashboard total apart and check its CSV](Demo-dashboard)

## Reports, dashboards and transfers

**Report menus**

- [Read the definition behind a dashboard number](Dashboard-indicators)
- [Build a report table from completed eForms](eForm-reporting)

**Worked examples**

- [Which bookings fall in December?](Bookings-by-date)
- [How many bookings and how many charts?](Count-bookings)
- [Which bookings have no same-day copy of a form?](Report-form-check)
- [Find documents by part of the description](Report-document-search)
- [Count saved copies of one eForm](Report-form-copies)
- [Look for records with matching details](Report-possible-duplicates)
- [Count charts by assigned provider](Report-provider-list)
- [Find blank phone or email fields](Report-contact-gaps)
- [Find ticklers by message and assignee](Report-tickler-search)
- [Search for a word in saved notes](Report-note-matches)
- [Compare Ontario invoice counts by chart provider](Report-invoice-count)
- [Count appointment statuses by day](Report-appointment-mix)

**Transfers**

- [Export a CDS package and confirm receipt](CDS-export-and-handoff)
- [Import a CDS transfer and reconcile the charts](CDS-import-and-reconciliation)
