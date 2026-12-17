# See a payment change a BC invoice

[Home](Home) / [BC billing](BC-billing) / Receive Payment

Here’s a handy way to read the invoice. Start at the bottom right. **Total** is the amount billed. **Balance** is what’s left. In this example an invoice for 23.00 gets a payment of 5.00. Watch which figures change.

## 1. Open the invoice

On a BC installation, choose **Master Record → Billing → Invoice List**. Click **Edit** beside the bill, then **View Invoice**. Look for **Receive Payment** beside the line item. In our example both the invoice number and the line number happen to be 1.

![Example private invoice before payment with 23.00 billed, zero payments and a 23.00 balance](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-before.png)

*Earlier example with a positive payment. For a negative entry, [compare the invoice with the account report](BC-report-balances).*

## 2. Enter a partial payment

Click **Receive Payment**. The smaller window identifies the invoice and line. Enter the amount, choose a payment method and click **Submit**. We entered **5.00** and chose **CASH** in the isolated demo.

![Receive Payment with invoice 1 and line 1, amount 5.00 and CASH selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-five.png)

*The amount box takes the payment being entered. CARLOS calculates the remaining balance.*

## 3. Read the confirmation

The next window says **Payment Received**. It repeats the credit, invoice number and line number. Choose **Close**.

![Payment Received confirmation showing a credit of 5.00 to invoice 1, line 1](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-saved.png)

*If you missed this window, reopen the invoice to find the payment before entering another one.*

## 4. Find the same payment in two places

Reopen **View Invoice**. A dated **Payment(CASH)** line appears below the original charge. It has a minus sign because it reduces the balance. In the totals box, **Payments** shows 5.00.

![After payment the invoice shows the cash transaction, 23.00 total, 5.00 payments and 18.00 balance](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-after.png)

*The Total is still 23.00. The Balance is now 18.00. The demo system displays a generic currency sign.*

Return to **Invoice List** and refresh the report. The same arithmetic appears across one row.

![Updated Edit Invoices row with amount 23.00, paid 5.00 and owed 18.00](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bc-partial.png)

*AMT is the original charge. PAID and OWED are the two columns that changed.*

**Print** and **Print With Notes** are separate buttons at the foot of the invoice. **Edit Invoice** returns to the editing controls. A CARLOS payment entry updates the billing record. This example used no bank or payer connection.

[BC invoice controls](BC-billing) · [Payments and Refunds report](BC-billing-reports#accounting-reports)

[Compare the amount and balance in a separate practice PDF](BC-report-balances). One line differed from the test expectation.
