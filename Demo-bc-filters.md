# How did one BC invoice become three?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day) with BC billing report access on the [practice system](Practice-setup). We used a generated patient with two MSP entries and a private one. Use the pictures if you don’t have the same mix. No payment, settlement or transmission is needed.

## Keep the person and dates fixed

Choose **Administration → Billing → Edit Invoices**. Check **Demographic**, service dates and provider. Keep the type boxes selected. Choose **Settled**, then **Create Report**. Read **Count** and the amount column.

![Settled returns invoice 12 with amount 31.62](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi14.png)

Change just the status to **Bill Patient**. Run the report again. The count is still one. Look at the invoice number.

![Bill Patient returns private invoice 13 for 45.00](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi17.png)

The number changed from **12** to **13**. A count on its own would have missed that.

## Check the type boxes

Choose **All** under status and clear **Private** above. Run the report. Look for the two MSP rows.

![Type and status choices before the two-row report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi20.png)

![Two MSP invoices totalling 54.62](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi21.png)

Select **Private** again. Keep **All** selected for status. Run the report.

![All types included before the next search](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi24.png)

![Three rows in the same date range with amount total 99.62](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi25.png)

## Try an earlier end date

The practice entries share one service date. With an end date earlier than that, the same list shows **No bills**.

![Date range excluding the three invoices gives a zero count](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-bc-filters-sbi28.png)

Restore the original dates and type choices. Compare the invoice numbers, then leave the report.

| Status | Private included | Rows in the original period | Amount |
|---|---|---:|---:|
| Settled | Yes | 1 | 31.62 |
| Bill Patient | Yes | 1 | 45.00 |
| All | No | 2 | 54.62 |
| All | Yes | 3 | 99.62 |

This is a separate exercise from the [two-line BC remittance](Demo-bc-remittance). The second-line discrepancy in that example remains open.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)

[Read a BC invoice row from left to right](BC-invoice-columns) · [Which BC screen will create this report?](BC-report-chooser)
