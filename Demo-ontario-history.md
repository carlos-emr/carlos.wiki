# Follow one Ontario invoice through three windows

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**You can follow along without saving a payment.** [Sign in](Your-first-day#sign-in) to an Ontario practice copy with report access. We used two local bills on one training record. One has a recorded payment. Use the pictures if your copy is empty.

## Start with Billing History

Use **Search**, open the Master Record and choose **Billing History**. Find the invoice number first. In this example **38** and **39** have the same date, 15 December.

![Billing History showing two invoices on 15 December](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv56.png)

| Invoice | Bill Type | What distinguishes this row |
|---|---|---|
| 38 | PAT, Settled | Fee 110.10 and Balance 0.00 |
| 39 | Bill OHIP | Fee 34.70 |

Keep **38** in mind. The two numbers beside the same name lead to different bills. Close the history.

## Compare two runs of Invoice Reports

Choose **Administration → Billing → Invoice Reports**. Choose the matching provider, service date range and demographic number. In the practice run that number was **3218**. Use **Create Report** each time you change a status.

This first picture is from **before** the automated practice payment. Under **Bill Patient**, invoice 38 had 110.10 billed and 0.00 paid.

![Invoice 38 in the original Bill Patient result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv39.png)

A different choice, **Invoiced**, returned the 34.70 entry. Check **Invoice #** before comparing amounts.

![The 34.70 row for invoice 39 under Invoiced](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv30.png)

The test then saved and settled the practice payment. The original browser table could still show the old values. Run the report again with **Settled/Paid**. Now invoice 38 shows 110.10 paid.

![Refreshed Settled/Paid report with 110.10 in Paid](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv53.png)

Go back to **Bill Patient** and run the report once more. It is empty for this record and date range. You already saw the bill in History.

![Bill Patient after settlement with no rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv55.png)

## Which day should I look at in Payment Received Report?

Open **Administration → Billing → Payment Received Report**. Find the provider and date range above **Generate Report**. Look for the **3rd Party Payments** heading lower down.

![Payment Received Report with separate payment sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv61.png)

In this exercise the service date was **15 December** and the recorded payment date was **18 December**. We included the payment date in the report range. Find number 38 and read across to **Payment Date** and **Outstanding Balance**.

![One row under 3rd Party Payments showing service date, payment date and zero balance](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-ontario-history-inv89.png)

The number, paid amount and remaining balance agree with the first picture. If the dates differ on your two screens, keep both dates with the report name. Close the reports and [log out](Your-first-day#log-out).

[Find a bill from the schedule’s Report menu](Ontario-report-centre) · [See how a payment is split across an Ontario bill](Ontario-private-payments) · [Find an Ontario invoice, payment or statement](Ontario-billing-reports)
