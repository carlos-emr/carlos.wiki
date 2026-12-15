# BC invoices, payments and Teleplan

[Home](Home) / [Office staff](Office-staff) / [Billing](Billing-and-payments)

Start on a BC installation with billing access and the provider's approved billing details. The clinic decides which service, diagnosis, payer and adjustment apply. Keep each invoice and payment tied to its own patient and line, especially if you have two billing windows open.

## Review or adjust an invoice

1. Open the patient's **Master Record → Billing → Invoice List**. The Bill Status view is scoped to this patient. Verify the service date, physician, bill number and status.
2. Select **Edit** for the intended bill. Check existing **Billing Notes** before changing fields. Review the amount and the reason for the adjustment with the billing lead.
3. Confirm the intended action. **Settle Bill** records a settlement and writes billing history. Use it only when the account is ready for settlement.
4. Reopen the same bill. Check status, retained notes, amount and history. An unexpected state after a lost response warrants checking history before another adjustment.

## Record a payment

From the adjustment screen choose **View Invoice → Receive Payment**. Confirm that the displayed bill and line match the payment. If the method list is empty or the invoice details are missing, close the popup and reopen from the correct bill.

Choose the approved payment method, check the date and enter the amount once. Compare the receipt and outstanding balance with the original amount. Review adjustments with their signs intact. In a rehearsal, include a partial payment and a negative entry approved by the billing lead. A negative amount needs a documented reason.

## Prepare a Teleplan batch

1. From **Administration → Billing**, choose the Teleplan simulation, select the billing physician and choose **Create Report**. Compare the proposed claims with the expected period, dates and amounts.
2. Reconcile omissions and warnings. Check claims with whole-dollar and single-decimal amounts down to the cent. Review ambiguous WCB entries separately. Resolve unexpected empty output before generation.
3. Use the generation screen only after approval. The same **Create Report** wording on that screen creates a file and activity record and updates claim status. Check the generated report and activity list.
4. Treat **Send** as a separate external action. If transmission is uncertain, match the original file and sequence with the remote response before taking further action. Keep a record of returns, rejects and unsettled balances.

For training, stop at simulation. Do not use a live payer connection to practise. An office changing province needs an operator-led migration assessment because province is selected when the database is created.

[Payments overview](Billing-and-payments) · [Requirements](Requirements-and-compatibility) · [Request support](Help-and-support)
