# Find a bill or a payment

[Home](Home) / [Office staff](Office-staff) / [Screenshots](Screenshot-capture-queue#billing)

**Follow a return** · [Ontario invoice 25](Demo-ontario-return) · [BC remittance](Demo-bc-remittance)

[Build a practice form](Demo-billing) · [Check an invoice total](Report-invoice-count)

Looking at the patient’s record and can’t find **Billing History**? On a BC installation the link in the left column is **Invoice List**. The billing menus depend on the province selected when the database was created.

| I want to… | Ontario | British Columbia |
| --- | --- | --- |
| Open a patient’s bill | [Billing History](Ontario-billing) | [Invoice List](BC-billing) |
| Find a bill by date or number | [Billing Correction and Invoice Reports](Ontario-billing-reports) | [Invoice List filters](BC-billing) |
| See payments | [Payment Received Report](Ontario-billing-reports) | [View Invoice and the balance](BC-payments) |
| Find file activity and returns | [OHIP files and returns](Ontario-billing) | [Teleplan and reconciliation](BC-billing-reports) |

## What the patient’s list tells you

In this earlier Ontario example we opened **M** and found **Billing History** directly below the **Billing** heading. **Create Invoice** opens a different window.

![Billing History highlighted in the Master Record above Create Invoice and Hospital Billing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-ontario-patient-links.png)

Open the Master Record, then the billing list. Look at the patient name at the top and the date range or search field above the rows. In this example the list has column headings but no matching invoices.

![Billing History with patient banner and columns for invoice number, doctor, appointment date, service code, diagnosis, balance and fee](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/billing-history.png)

*The date and invoice number help distinguish two bills for the same patient.*

## Looking for the report on the schedule?

On the Ontario installation click **Report**, then **Generate a billing report**. It’s lower down the list than **Day Sheet**.

![Report List with Generate a billing report below Waiting List](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-list-billing.png)

The report opens with separate **Unbilled** and **Billed** choices. Set the provider and dates for your search, choose the list you need and click **Create Report**. Here’s the form before running it.

![Ontario Billing Report with Unbilled selected, two date boxes and Create Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-ontario-report-selection.png)

Looking for **Invoice Reports** or **Payment Received Report** instead? Open **Administration → Billing**. These links are near the bottom of the Ontario menu.

![Ontario Billing menu with Invoice Reports and Payment Received Report near the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-ontario-billing-menu.png)

## Does submitted mean paid?

**Submitted** describes the submission. A return or remittance has its own entry. Use the claim or invoice number to find the matching response. For private billing you can see an example where the amount billed stays at 23.00 while [a payment changes the balance to 18.00](BC-payments).

If the window closed unexpectedly, open the original invoice or batch again. Its current status and history show how far the operation got in CARLOS. External delivery can have a separate confirmation.

[Patient search](Patient-registration) · [Billing defaults](Personal-preferences) · [Connected services](Integrations-and-services)

## Find the right billing screen

- [Find a billing setting in Ontario or BC](Billing-menus)
- [Build an Ontario billing form and check the result](Demo-billing)
- [Look up a BC fee code and edit its associations](BC-billing-associations)

## Find a billing task by province

**Ontario**

- [Find private codes, premiums and billing locations in Ontario](Ontario-billing-setup)
- [Correct a saved Ontario invoice](Ontario-invoice-correction)
- [Where did the rejected claim go?](Ontario-returns)
- [See how a payment is split across an Ontario bill](Ontario-private-payments)

**British Columbia**

- [Create and reopen a private code in BC](BC-private-fees)

## Read the provincial screens

- [Start in the billing window your installation has](Billing-by-province)
- [An invoice number, a payment period or a patient statement?](Ontario-report-chooser)
- [Read a BC invoice row from left to right](BC-invoice-columns)
- [Which BC screen will create this report?](BC-report-chooser)

## Compare a report with the original rows

- [Find a bill from the schedule’s Report menu](Ontario-report-centre)
- [When Amount and Balance differ on a BC report](BC-report-balances)
