# See how a payment is split across an Ontario bill

[Billing and payments](Billing-and-payments) / [Ontario invoices](Ontario-billing-reports)

Open the patient’s invoice in **Correction** and look for **Payments List** on a bill that supports payments. The amount at the top belongs to the entire transaction. The rows below show how it was divided among the items.

![Billing History with the three-item invoice in the second row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-billing-history-with-the-three-item-invoice-in.png)

![Payments List beside a balance of 73.89 before any payment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-payments-list-beside-a-balance-of-73-89.png)

## Follow one payment across three items

The three charges on our training bill are $11.23, $24.57 and $38.09. In the row selector choose **Payment** for the first two items. Enter $3.21 and $5.43. Leave the third line alone. Pick the payment method and save the transaction. The new row in **Payments List** is for $8.64.

![First payment entered against two of the three charges](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-first-payment-entered-against-two-of-the-three.png)

| Item | Charge | First payment | Balance after that payment |
| --- | --- | --- | --- |
| First | $11.23 | $3.21 | $8.02 |
| Second | $24.57 | $5.43 | $19.14 |
| Third | $38.09 | $0.00 | $38.09 |
| Total | $73.89 | $8.64 | $65.25 |

Click **view** beside the payment. The detail window shows two allocations. The third charge is still on the invoice. It received no part of this transaction.

![Payments List with a single transaction and a view link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-payments-list-with-a-single-transaction-and-a.png)

![Billing Correction after the first payment showing 8.64 paid and 65.25 still owing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-billing-correction-after-the-first-payment-showing-8.png)

## Compare the three totals

Open the invoice again. **Total** is the original charge, **Payments** is the amount credited so far, and **Balance** is the amount still owing. Here’s how our three saves changed the same training invoice.

![Second payment reflected in the totals of 20.66 paid and 53.23 remaining](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-second-payment-reflected-in-the-totals-of-20.png)

![Payment history with three transactions and their separate detail links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-payment-history-with-three-transactions-and-their-separate.png)

| Payment just entered | Allocation across items 1, 2 and 3 | Payments to date | Balance |
| --- | --- | --- | --- |
| $8.64 | $3.21, $5.43, $0.00 | $8.64 | $65.25 |
| $12.02 | $8.02, $4.00, $0.00 | $20.66 | $53.23 |
| $53.23 | $0.00, $15.14, $38.09 | $73.89 | $0.00 |

**Save & settle** changes the account status as well. It’s a separate action from entering a partial amount. If the window closed, check both the payment history and the invoice display before repeating an entry.

![Final amount paid of 73.89 and a balance of zero](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-final-amount-paid-of-73-89-and-a.png)

![Payment Received Report with the third-party payments section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-payment-received-report-with-the-third-party-payments.png)

[End Year Statement](Ontario-billing-reports) · [See the BC payment example](BC-payments)
