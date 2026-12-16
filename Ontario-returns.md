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

## Did the return arrive twice?

Start with the **payment date**, record count and amount in **Billing Reconciliation**. The read date can be the same on two different files. Our isolated Ontario copy used invented returns, including dates in 2004. No file went to a payer.

Here's the **Upload MOH files** window with a practice file chosen. We controlled the file contents so we could tell an identical replay from a new adjustment. On a working system, use the existing rows to check a suspected duplicate before considering another upload.

![Practice file selected in the Ontario upload panel](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr04.png)

The original row has payment date **20040615**, **2/2** and **34.70**. Its **Error**, **Summary** and **Report** links answer different questions. [Read the original example](Demo-ontario-return) for the individual amounts.

![First return with its three viewing links and Settle action](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr05.png)

After the test settlement, **Settle** disappeared. The same row was still available to read. The paid claim was settled and the rejected claim stayed billed.

![Original return after settlement with the viewing links still present](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr17.png)

We presented the very same bytes again in the test. There was still only one original return. The stored header and detail counts and the financial effect stayed the same.

![One original row after the identical practice file was read again](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr19.png)

### A different file for the same claim

The next file carried an adjustment. Now there are **two** rows. The new one has payment date **20040616**, **1/1** and **−5.00**. The earlier row is still **34.70**.

![Separate negative adjustment above the original return](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr23.png)

In **Report**, read the cheque amount. In **Summary**, match the billing number and read the sign on the **Paid** amount.

![Adjustment report with a negative five-dollar cheque amount](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retrreport.png)

![Summary showing billing number 29, zero invoiced and minus five paid](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retrsum.png)

After the adjustment was settled and the same adjustment file read again, the list still showed those two returns. The two amounts net to **29.70**. The local test also checked that the rejected and unrelated records kept their previous values.

![Both original and adjustment visible with no further Settle links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-ontario-returns-retr28.png)

If your figures differ, keep the filenames, read and payment dates, counts and report totals together for the billing administrator. A repeated date alone won't tell you whether the file is a duplicate.
