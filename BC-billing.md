# BC billing in CARLOS

[Home](Home) / [Billing](Billing-and-payments) / British Columbia

Looking for **Billing History**? On a BC installation, look under **Billing** on the left side of the Master Record. You’ll see **Invoice List**, **Check Eligibility** and **Create Invoice**. Once you open **Invoice List**, the heading changes to **Edit Invoices**. You’re in the right place.

![BC Master Record with Invoice List, Check Eligibility and Create Invoice in the Billing section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-record.png)

*These screens come from a BC installation with fictional demonstration records. The province shown in a patient address can differ from the server’s billing province.*

[Open a bill](#find-an-invoice) · [See a partial payment](BC-payments) · [Teleplan and reports](BC-billing-reports)

## Start a new invoice

Use **Create Invoice** to open **BC Billing**. The patient’s name stays at the top. **E-Chart** and **Invoice List** are links back to this patient’s other records.

![BC Billing with billing form and type selectors, service dates, referral and code fields and Continue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-invoice.png)

*Billing Form changes the set of choices on the page. Billing Type has a separate selector for MSP, WCB, ICBC, Private and Do Not Bill.*

The magnifying glasses do different jobs. One beside a referral field opens the doctor lookup. One beside a service field opens **Service Code Search**. The **.5** button beside a unit field enters a half unit in that particular row.

<details>
<summary>Show the service code lookup</summary>

![Service Code Search with Code and Description columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-service.png)

*The lookup can return a code to the invoice. This example shows the empty search state.*

</details>

<details>
<summary>Show the referral doctor lookup</summary>

![Referral Doctor search showing Code, Name, Specialty, City and Phone](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-doctors.png)

*The referral lookup shows contact information alongside the code.*

</details>

**Continue** moves to the next part of bill entry. The buttons and fields you see there depend on the billing type. The [BC payments example](BC-payments) starts with a saved private invoice.

## Find an invoice

Open **Invoice List**. Read **Results for Demographic** at the top. In the training example there’s one private invoice.

![Edit Invoices filtered to one patient with a private invoice and columns for amount, paid and owed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-invoices.png)

*The amount is 23.00. Nothing has been posted to it yet. The Paid column is zero and Owed is 23.00.*

- The **MSP**, **WCB**, **Private** and **ICBC** boxes limit the types displayed.
- The provider and service date fields narrow the list further. **All** in the status row applies to status. The other filters still count.
- **Create Report** refreshes the list. **Edit** at the end of a row opens that bill.
- The boxes at the left select rows for the actions below the table. **Settle** and **Reprocess And Resubmit** act on selected entries.

## Review or adjust an invoice

The **Correction** screen includes the office claim number, patient information, billing information, codes, **Billing Notes** and **Bill Transaction History**. **View Invoice** is at the top in the patient information area.

![BC Correction screen with View Invoice at the top, billing fields and diagnostic codes below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-adjust.png)

*Use View Invoice to see the itemised amount. Scroll down to see billing notes and the transaction history.*

**Reprocess Bill**, **Resubmit Bill**, **Reprocess and Resubmit Bill** and **Settle Bill** are separate actions. **Settle Bill** records a settlement in the billing history. To see payments on a private invoice, open **View Invoice**. **Receive Payment** starts a new payment entry.

If the window closes during an adjustment, reopen the same bill. Compare the office claim number, status and **Bill Transaction History** before repeating a change.

[Record a payment and see the balance](BC-payments) · [Find a billing report](BC-billing-reports) · [Ontario billing](Ontario-billing)

## Edit a fee or association

- [Look up a BC fee code and edit its associations](BC-billing-associations)
- [Create and reopen a private code in BC](BC-private-fees)
