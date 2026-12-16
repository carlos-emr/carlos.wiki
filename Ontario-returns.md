# Where did the rejected claim go?

[Ontario billing](Ontario-billing) / [Invoice Reports](Ontario-billing-reports)

**Practice demo** · [Match a return to its invoice and a saved edit](Demo-ontario-return)

There are three different lists worth knowing. **Invoice Reports** shows the bill’s state. A claims error report carries rejection information. **Billing Reconciliation** lists remittance advice files and their payment details.

## Find a rejection

Open **Administration → Billing → Invoice Reports**. Set the provider and service dates, select **Rejected** and choose **Create Report**. Look at the invoice number and the message on the same row.

The **Status** checkbox on a rejection changes the indicator on the error entry. It’s separate from changing the underlying invoice. Open the original number to see the bill itself. [See the correction window](Ontario-invoice-correction).

![Ontario error report with the returned items listed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-ontario-error-report-with-the-returned-items-listed.png)

## Open a return already in CARLOS

In **Billing Reconciliation**, find the date, amount and record count. A single return can contain many items. Use the links on that row.

| Open | What you’ll see |
| --- | --- |
| **Report** | The return details, including its individual entries. |
| **Summary** | A provider selector and **Generate** for the totals. |
| **Error** | A provider selector and **Generate** for the exceptions. |
| **Settle** | A confirmation for a change to the return and matching claims. |

For example, one return might contain a paid line and a rejected line. A settled return can leave the rejected line unpaid. Look up the individual invoice when the overall status and the amount on one bill seem inconsistent.

![Billing Reconciliation with Report, Summary and Error on the return row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-billing-reconciliation-with-report-summary-and-error-on.png)

![Summary with the provider list and Generate button before any amounts have loaded](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-summary-with-the-provider-list-and-generate-button.png)

## Where was the file loaded?

**Administration → Billing → Upload MOH files** has a file chooser and **Create Report**. Here, that button processes an input file. If you’re looking for an existing import, start with the reconciliation list. Uploading a second copy is a different action from opening the first report.

![Upload MOH files with a synthetic return file selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-upload-moh-files-with-a-synthetic-return-file.png)

[Payment Received Report](Ontario-billing-reports) · [BC returns](BC-billing-reports)
