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

## If you see a difference

Keep the two report settings and the exact column names together. Compare the same invoice number on both copies. Don’t enter a second payment to make a report match this example. Reproduce the difference with test data and give support the build, report type, filters and the two values. The cause and the correct treatment of that entry still need review.

[Compare three BC reports for the same day](Demo-bc-report-pdfs) · [See a payment change a BC invoice](BC-payments) · [Which BC screen will create this report?](BC-report-chooser)
