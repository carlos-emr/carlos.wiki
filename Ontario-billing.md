# Ontario claims, returns and reconciliation

[Home](Home) / [Office staff](Office-staff) / [Billing](Billing-and-payments)

[Choose a report window](Ontario-report-chooser) · [Check an empty invoice list](Demo-ontario-filters) · [Compare the two provincial menus](Billing-by-province)

Use this page for an Ontario installation. The clinic's billing lead supplies current fee rules, service codes, program and authorization. Keep a claim identifier and its batch or return reference in the approved billing system. A name and service date alone can match several bill lines.

For an existing number or a date range, [find an invoice, payment or year-end statement](Ontario-billing-reports).

## Enter and verify one visit

1. Open billing from the intended scheduled visit. Check the patient's coverage, service date, billing provider, group and location. A visit entered later may have a different service date from today's date.
2. Select the correct bill type. An OHIP entry, a workers' compensation entry and a third-party invoice follow different paths. Recheck the form after changing the type.
3. Enter the approved service, units, diagnosis and referral details as required. Compare each line and the calculated total with the authorised work. Resolve a missing calculation before proceeding.
4. Save once. Use **Search → Master Record → Billing History** to find the entry and check its identifier, program, provider and amount. If the response was interrupted, check here before entering another claim.

![Ontario Billing entry form with service codes, units, diagnosis, billing physician and visit settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/invoice.png)

*This is a demonstration of the form. Use the clinic’s approved codes and current fee schedule. No claim was submitted.*

## Correct a saved bill

Find the precise row in **Billing History** and choose **Edit**. Compare the stored code, units and diagnosis with the correction request. Check the claim's submission state before saving. Reopen the bill and check the changed fields and total. **Unbill** requires its own confirmation and affects the billing record. It cannot recall a transmitted file. Route submitted claims through the clinic's return and correction process.

Under **Administration → Billing → Invoice Reports**, select the period and criteria and choose **Create Report**. Compare the resulting invoice list with the schedule and billing history. Investigate missing encounters before closing the period. A non-billable appointment can legitimately appear on an unbilled list.

## Simulate the batch before generating it

![Billing menu with Simulation OHIP File just above Generate OHIP File](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/billing-menu.png)

*Start with Simulation OHIP File. The next menu item generates a file and changes the claims.*

1. Open **Administration → Billing → Simulation OHIP File**. Choose the provider and date window, then **Create Report**. Compare the open claims, fee codes, count and total with the agreed batch.
2. Check **Summary View** and investigate any discrepancy with the individual rows. A simulation leaves the claims available for review.
3. Once approved, use **Generate OHIP File** for the same provider and dates. Confirm the selection again before **Create Report**. Generation changes the included claims and records a batch. Retrieve the file through the authorized workflow. If a download stalls, check for the existing batch before generating another.

![Simulation OHIP File with provider, dates and Summary View controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/simulation.png)

*Simulation provides a preview before generation. · Beta11 demo*

## Track a file and its return

| Step | Evidence to keep |
| --- | --- |
| Generate a file | Physician, claim count, total, file reference and any excluded entries. A simulation is a review step only. |
| Submit through MCEDT, where enabled | Submit once, refresh the resource list and look for the matching Ministry confirmation. If the response is missing, reconcile the original resource before any retry. |
| Receive a claims error file | Under **Administration → Billing → Upload MOH files**, identify the E file, check its period and review the reported claim and reason before correction. |
| Receive remittance advice | Identify the P file, choose **Create Report** and find it in **Billing Reconciliation**. Match the period and provider to the submission. |
| Review and settle | Open **Report** for detail. In **Summary** and **Error**, choose the provider and **Generate**. Compare paid, adjusted and unresolved amounts with the original claim and remittance before confirming **Settle**. |

A blank error list cannot establish full payment. Check totals and carry unresolved lines into the next reconciliation. Keep any private invoice receipts and balances separate from public claim settlement.

[Billing overview](Billing-and-payments) · [Reporting](Reporting-and-data-quality) · [MCEDT account changes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/mcedt-account-deployment.md)

## More illustrated guides

- [Correct a saved Ontario invoice](Ontario-invoice-correction)
- [Where did the rejected claim go?](Ontario-returns)
- [See how a payment is split across an Ontario bill](Ontario-private-payments)

## Edit the form and its lists

- [Find private codes, premiums and billing locations in Ontario](Ontario-billing-setup)
- [Build an Ontario billing form and check the result](Demo-billing)
- [Read the two sets of columns on a Visit Report](Visit-report)
