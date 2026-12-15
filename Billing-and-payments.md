# Billing and payments

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Office staff](Office-staff)

Open billing from an encounter and you will see the patient, provider, service date, and fields configured for the clinic’s province. The claim can then pass through several states: saved, submitted, returned, and eventually reconciled. CARLOS shows those states in different views; your clinic’s billing rules supply the codes and decisions behind them.

## Enter and inspect a claim

Open billing from the relevant encounter. The form shows the patient and provider context, date of service, and the code fields available for the configured province. Enter the codes and other claim details supplied by your clinic’s billing process, then use the save or submit control appropriate to your account. Reopen the claim to see what CARLOS retained.

Choose the provincial workflow before proceeding. [Ontario billing](Ontario-billing) covers OHIP files and returns. [BC billing](BC-billing) covers Teleplan and account reports. The provincial guides explain how to check a claim that appears to have stalled.

![Billing History with patient banner, invoice number, doctor, appointment date, service code, diagnosis, balance and fee](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/billing-history.png)

*This example has no invoices. Check the correct chart, search field and claim history before entering anything again.*

## Follow the displayed claim status

The claim or batch list shows whether a submission is pending or has returned a response. Open the item to see its identifier and current state. A submitted state means CARLOS recorded the submission; it does not itself mean payment. Returned reports, rejections, and remittances have their own entries, which can be compared with the original claim.

For private invoices or payments, the available screens depend on clinic configuration. The invoice, receipt, and balance views show what CARLOS recorded; questions about codes, fees, or reconciliation belong with the clinic’s billing lead.

## Related pages

[Patient registration and demographics](Patient-registration)

**For your technical support team:** [Integrations and services](Integrations-and-services).
