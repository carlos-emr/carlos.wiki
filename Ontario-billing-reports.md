# Find an Ontario invoice, payment or statement

[Home](Home) / [Billing](Billing-and-payments) / [Ontario billing](Ontario-billing)

Have an invoice number? Start with **Billing Correction**. Have a month, a provider or a patient number? **Invoice Reports** is usually the shorter route. Both are under **Administration → Billing** on this Ontario installation.

## Look up one bill

**Billing Correction** has a short box for **Invoice No** and separate boxes for **OHIP Claim No**. Enter the identifier you have and click **Search**. The patient information appears below the search area.

![Billing Correction with separate fields for an invoice number and an OHIP claim number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-search.png)

*The number at the top selects the bill you’re about to view. [See the correction screen](Ontario-billing#correct-a-saved-bill).*

## Find a group of invoices

Open **Invoice Reports**. The checkboxes across the top are billing types. Select the provider and use **Start** and **End** for the date range. The **30**, **60** and **90** links are handy for going back a set number of days.

![Invoice Reports with billing types, provider, date range, service code, demographic and payment date filters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-invoice-reports.png)

*The Demographic field takes the patient’s record number. Claim No and Serv. Code have their own boxes.*

Scroll down past **Payment Start** and **Payment End**. Check the status. Here **Invoiced** is selected. Choose **Create Report**. Use the smaller **Search** just above the table to narrow the rows returned.

![Bottom of Invoice Reports with Invoiced selected, Create Report, empty table and totals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-results.png)

*This example has zero rows. Check the status as well as the dates if you expected a longer list.*

## Where are the payments?

**Payment Received Report** asks for a provider and two dates. Click **Generate Report**. The headings below show invoice number, service date, claimed amount, amount paid, adjustments and error code.

![Payment Received Report showing date fields and Ministry of Health Payments column headings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-paid.png)

*The payment report has its own date range.*

**Billing Reconciliation** lists return information by read date, payment date, payable, record or claim count, total and status. In our training clinic there are no payer returns. [Ontario files and returns](Ontario-billing#track-a-file-and-its-return) explains what the stages mean.

<details>
<summary>Show the reconciliation headings</summary>

![Empty Billing Reconciliation table showing read date, payment date, totals, action and status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-reconcile.png)

</details>

## Print a statement for one patient

Open **End Year Statement**. Use the magnifying glass to find a **Patient Name**, then fill **Start Date** and **End Date**. **Create Statement** is the first button. **Print PDF** is grey in this empty example.

![End Year Statement with patient search, two date fields and a disabled Print PDF button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-endyear.png)

*The title says End Year. You can see both ends of the date range on the form.*

## Where do those choices come from?

The two setup screens below change options available in billing. They have their own entries under **Administration → Billing**.

<details>
<summary>Show the service code editor</summary>

![Manage Billing Service Code with code, Search, description, style and fee fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-code.png)

*Manage Billing Service Code starts with a five-character code search. The fee shown as an example is a field hint.*

</details>

<details>
<summary>Show the payment type list</summary>

![Manage Billing Payment Type listing payment names, IDs and Edit and Delete links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/on-payment-type.png)

*Manage Payment Type changes the list of payment labels. Individual payments appear in the reports above.*

</details>

These screenshots demonstrate the controls with fictional data. No claim was sent and no payer return was imported.

[BC billing reports](BC-billing-reports) · [Billing and payments](Billing-and-payments)

## More illustrated guides

- [Correct a saved Ontario invoice](Ontario-invoice-correction)
- [Where did the rejected claim go?](Ontario-returns)
- [See how a payment is split across an Ontario bill](Ontario-private-payments)

[Read the shorter Report Center list](Ontario-report-centre) · [Check a settled invoice across three windows](Demo-ontario-history)
