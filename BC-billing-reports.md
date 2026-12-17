# BC billing reports and Teleplan screens

[Home](Home) / [BC billing](BC-billing) / Reports

**Checking a local report?** [Compare three PDFs for one day](Demo-bc-report-pdfs). The [balance on one practice row differed from the automated expectation](BC-report-balances).

[Choose between the six report types](BC-report-chooser) · [Compare two MSP entries with a private entry](Demo-bc-filters) · [Follow the amount columns](BC-invoice-columns)

**Practice demo** · [Find the $31.50 difference in a BC return](Demo-bc-remittance)

Several BC screens have a button called **Create Report**. Look at the heading above it. On one screen you’ll get a list. On **Generate Teleplan File**, the same button can create a submission file and change the included claims.

## Where are the reports?

**Report → Generate a billing report** on the schedule opens a choice of **Unbilled** or **Billed**. The provider and service date range are on the same screen. For an unbilled report there are separate boxes for no-shows and cancelled appointments.

![BC report centre with Unbilled and Billed choices, provider selector and service date range](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-filters.png)

For accounting, files and returns, open **Administration → Billing**.

![Expanded BC Billing menu showing Simulate Submission File, Generate Teleplan File, upload and accounting options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-menu.png)

*The two Teleplan file actions sit next to one another.*

## Accounting Reports

Choose **Accounting Reports**. Select the payee, provider and account. The **Report Type** list includes Invoice, Rejection, Accounts Receivable, Write-Off and two payment and refund views. Use the date fields, output format and insurer boxes to define the report.

![Accounting Reports with Payments and Refunds (Cash) selected and PDF and insurer controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-account-type.png)

*This selector changes the report type. For one payment on one invoice, go straight to [View Invoice](BC-payments).*

## Simulate Submission File

Choose **Simulate Submission File**. The screen has a provider, **Billing date from** and **Through**. **Create Report** here runs the simulation.

![Simulate Submission File with two date fields and Create Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-trial.png)

*The pair of billing date fields helps distinguish the simulation screen.*

## Generate Teleplan File

The generation screen shows a provider selector, **Activity List** and **Show Archive**. **Create Report** here generates a file. The list below has columns for provider, group, creation date, claims and records, Teleplan, MSP filename and HTML filename.

![Generate Teleplan File with Activity List, Show Archive and file columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-create-file.png)

*This empty demonstration list shows the controls. Generating a file and transmitting it are separate operations.*

A generation run adds an activity record and can update claim status. **Send** is the external transmission step. If the browser stops responding, find the original file and sequence in the activity list and compare them with any response before sending again.

## Where do the returns appear?

**Upload Remittance Files** opens **Teleplan Billing Report Generator**. The file field on this build says **Select diskette**. It opens the browser’s file chooser.

![Teleplan Billing Report Generator with file chooser and Create Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-file-picker.png)

**MSP Reconcilliation Reports** is the spelling in this build’s menu. That screen lists the payment date, payee, amounts billed and paid, balances and status.

![Billing reconciliation table with payment date, amounts, balance, action and status columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-reconciliation.png)

*There are no imported returns in this training installation.*

These screenshots show the local BC installation. No Teleplan file was transmitted and no payer response was used.

[BC invoice list](BC-billing) · [Payment example](BC-payments) · [Other reports](Reporting-and-data-quality)

## Which return did the invoice link open?

**Open discrepancy on the beta 11 candidate.** We created two synthetic BC invoices and three remittance lines. The first invoice had two sequences. Its link showed the earlier number. A separate invoice opened its expected line. The comparison below is entirely local.

Start in **Invoice List**. Use the filters to narrow the period, then find the invoice in **Edit Invoices**. Read the sequence on the row itself.

![Invoice filters and the Edit Invoices table headings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-bc-billing-reports-msp05.png)

![Two training invoices with linked sequences and distinct amounts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-bc-billing-reports-msp07.png)

| Office number | Lines supplied to the test | Link shown | Rows that opened |
|---|---|---|---|
| 0000019 | 0000101 for 33.70 and 0000102 for 15.00 billed, zero paid | **0000101** | One, 33.70 paid |
| 0000020 | 0000201 for 45.00 | **0000201** | One, 45.00 paid |

Open the first sequence and compare **Office No**, **Service Code**, **Billed Amount** and **Paid Amount**. Our window showed **1 Record found**. The second line for that office number, service code 00110, was missing here.

![First office number with a single 33.70 line in the returned report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-bc-billing-reports-mspfirst.png)

Return to the list and check the second office number before opening its link.

![Second link on the 45.00 row in the same filtered list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-bc-billing-reports-msp08.png)

![Second office number with its expected single 45.00 line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-bc-billing-reports-mspsecond.png)

We reproduced the first discrepancy on a second set of synthetic invoice numbers. Treat the sequence link as a view into the data. If the list and the return disagree, retain the original report and record the office number, expected and displayed sequences, amounts and CARLOS build for restricted support review. Leave the difference open until it's accounted for.

[Compare billed and paid amounts in a separate saved BC report](Demo-bc-remittance).
