# Read a BC invoice row from left to right

[Home](Home) / [All topics](Contents) / [Billing](Billing-and-payments)

Open a training **Master Record → Billing → Invoice List**. Check the number beside **Results for Demographic**. This example uses the BC practice installation.

![The BC training record with the Invoice List link under Billing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-bc-invoice-columns-bcpatient.png)

![The Edit Invoices heading with the patient’s name and number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-bc-invoice-columns-bcbilltop.png)

## First read the filters

The four type boxes are near the top. Provider, service dates and demographic help set the scope. Status is another choice below.

![Payer boxes and provider selection for the patient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-bc-invoice-columns-bcpayer.png)

![Service filters, status buttons and the heading row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-bc-invoice-columns-bcrow.png)

If **Seq #** is a link, [compare the invoice, office number and line count](Demo-bc-sequences). On the practice copy the first link displayed the earlier number and the window showed one of two expected lines.

## Then read the amounts

Here the row is marked **Pri** and the status column says **BP**. The three amounts in the practice row tell a useful story.

![Invoice 1 with a private billing entry](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-billing-by-province-bcbilling.png)

![AMT, PAID and OWED side by side with the Edit link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-bc-invoice-columns-bcdetails.png)

| Column | In the exercise |
|---|---:|
| AMT | 23.00 |
| PAID | 5.00 |
| OWED | 18.00 |

The figures on this row agree with 23.00 less 5.00. We left **Edit**, **Reprocess And Resubmit** and **Settle** alone. [Follow the saved practice receipt](BC-payments) for a different view of the same fields.

[See a payment change a BC invoice](BC-payments) · [BC billing reports and Teleplan screens](BC-billing-reports) · [Where did the other $31.50 go on this BC return?](Demo-bc-remittance)
