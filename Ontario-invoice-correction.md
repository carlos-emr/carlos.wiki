# Correct a saved Ontario invoice

[Ontario billing](Ontario-billing) / [Invoice Reports](Ontario-billing-reports)

The two save buttons on **Correction** are easy to mix up. **Save&Correct Another** stores your changes and brings back an empty invoice lookup. If the boxes clear after you click it, the empty screen is expected.

## Start from the patient

Open **Master Record → Billing History**. Find the row by date and invoice number. The invoice number opens the bill display. **Edit** opens the correction window. You can also start from **Administration → Billing → Billing Correction** if you have the number.

![Two Ontario invoice numbers in Billing History with Edit and Update links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-two-ontario-invoice-numbers-in-billing-history-with.png)

![Invoice and patient details at the top of Billing Correction](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-invoice-and-patient-details-at-the-top-of.png)

## Follow a change to one line

In a training invoice, look for the service code, units, fee and diagnosis columns. Suppose one fictional line has a unit fee of 12.00. If that fee is calculated per unit, changing the units from one to two gives a line amount of 24.00. Reopen the saved bill to see the total CARLOS stored. These figures illustrate the arithmetic only.

**Save** applies the changes to the current invoice. **Save&Correct Another** also clears the lookup so you can enter another number and click **Search**. The next bill brings in its own codes, units and status. To see the first adjustment again, search by the first invoice number.

![Correction screen back at the invoice search after Save and Correct Another](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-correction-screen-back-at-the-invoice-search-after.png)

## Did that change the payer’s response?

A correction changes the bill that CARLOS stores. **Rebill**, the [submission file](Ontario-billing) and a [return from the payer](Ontario-returns) have separate controls and records. If the popup closes unexpectedly, find the invoice in **Billing History** and compare the saved row with the change before repeating it.

[Patient payments](Ontario-private-payments) · [Billing by province](Billing-and-payments)
