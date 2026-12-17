# When Amount and Balance differ on a BC report

[Home](Home) / [All topics](Contents) / [Billing](Billing-and-payments)

Start with the **Invoice Report** PDF. Compare the printed date range, account and insurer on both copies. A header mismatch is a good reason to reopen the report form first.

## Follow one invoice number across both copies

Here’s the [original four-line report](Demo-bc-report-pdfs). Find **54-54** and **55-55** in the **Inv#-Line#** column. On both lines the two amounts at the right start out equal.

![Before the local test entries, the two total columns both read 230.23](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc01rows.png)

On a disposable database the automated test added local payment and adjustment examples and ran the **same report** again. Read **Balance** on those two lines now.

![Second PDF with balances of 11.24 and 10.69 on the two changed lines](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-bc-report-balances-rc07rows.png)

| Row | Original | Expected by the test | PDF showed |
|---|---:|---:|---:|
| 54-54, MSP | 10.01 | 8.78 | **11.24** |
| 55-55, Pri | 20.02 | 10.69 | 10.69 |

**The first row is unresolved.** The test expected a reduction of 1.23. The PDF shows an increase of 1.23. The second row matched. At the foot of the report **Amt** stayed at 230.23 and **Balance** became 222.13. The check failed.

## Does the spreadsheet show the same balance?

Yes, for this test. We repeated the example with a new account and new invoice numbers. Leave **Select Account**, the two dates and the insurer selections unchanged between runs. Match the invoice and line number even if the rows appear in a different order.

1. In [Accounting Reports](Demo-bc-report-pdfs), open the **Invoice** PDF. Find **75-75**. **Amt** is 10.01. **Balance** is 11.24.

![Invoice PDF showing 75-75 with 10.01 and 11.24, and 76-76 with 20.02 and 10.69](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-invoicedetail.png)

2. Change the report to **Accounts Receivable**. The PDF says **Aged Accounts Receivable**. Look in the **0 - 30** column for this example. The two rows are in different status groups.

![Aged Accounts Receivable with 76-76 under BP and 75-75 under NOSUB](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-balancedetail.png)

3. Download both spreadsheet reports and find the same identifiers. The first export calls the column **Balance**. The second uses **0 - 30 Days**. Here are the rows we read from the two CSV files.

![Invoice and receivable CSV rows with matching values in a different order](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-csvbrief.png)

| Invoice | Stored history in this test | Test expected | Both PDFs and both CSVs |
|---|---|---:|---:|
| 75-75 | One internal adjustment of **−1.23** | 8.78 | **11.24** |
| 76-76 | Payment of 7.11 and adjustment of 2.22 | 10.69 | 10.69 |

The printed figure is consistent with subtracting a negative number, **10.01 − (−1.23)**. The [automated check](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/billing-bc-account-report-types-playwright-checks.js) expects **10.01 − 1.23**. We recorded both results. The intended treatment of the signed entry needs confirmation from the billing maintainer. Switching the file format didn’t resolve it.

## If you see a difference

Keep the two report settings and the exact column names together. Compare the same invoice number on both copies. Don’t enter a second payment to make a report match this example. Reproduce the difference with test data and give support the build, report type, filters and the two values. The cause and the correct treatment of that entry still need review.

[Compare three BC reports for the same day](Demo-bc-report-pdfs) · [See a payment change a BC invoice](BC-payments) · [Which BC screen will create this report?](BC-report-chooser)
