# Where did the other $31.50 go on this BC return?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · BC beta 11 practice copy · BC billing access and an already loaded fictional multi-line return.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Administration → Billing**. Use the pictures if you don’t have that return.

This return has a **$54.50** billed amount and a **$23.00** cheque. We’ll follow the remaining **$31.50** to an office claim, then check the downloads.

The example uses a fictional remittance and a simulated transferred line. No file went to a payer. If the return is already in CARLOS, start at the reconciliation list.

**Looking at a Seq # link in Invoice List?** [Compare the link with its lines](Demo-bc-sequences). That separate two-invoice example still showed the earlier number on one link.

## Find the right row

Open **Administration → Billing**. **Upload Remittance Files** opens **Teleplan Billing Report Generator**. Our test selected a synthetic file in **Select diskette**. Uploading a return changes billing records.

![BC billing administration menu with the remittance and reconciliation choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-bra02.png)

![Teleplan Billing Report Generator with the local training return selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-bra04.png)

Choose **MSP Reconciliation Reports**. Match the payment date **20261216** and payee. Read across the row before opening anything.

![Reconciliation list showing 54.50 billed, 23.00 paid and 23.00 cheque](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-bra05.png)

## Compare Summary and Detail

Choose **Summary**. Practitioner **95891** has **54.50** billed and **23.00** paid. On this file there is one practitioner, so those totals agree with the payee row.

![Practitioner summary and separate adjustment and message sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-bratotals.png)

Return to the list and choose **Detail**. Look for office number **0000007**. Here it occurs twice.

![The local S03 refusal and transferred S00 line sharing the same office number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-braviewgentas00.png)

| Line in this example | Billed | Paid | How to tell |
| --- | ---: | ---: | --- |
| S03 | $31.50 | $0.00 | Explanation AA and a local claim link |
| S00 | $0.00 | $0.00 | Transferred line with HS and no local edit link |

Follow **0000007** on the **S03** line. The correction screen shows the office claim number and explanation **AA**. Compare it to the sequence **0000003**. The office number and sequence refer to different things. We closed the window without editing the claim.

![The linked BC claim with office number 0000007 and the return’s explanation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-brainvoice.png)

The **Billed** screen also shows the two lines for this office number. Use the line type as well as the number when comparing it with the downloaded file.

![Billed report for the refusal with the two zero payment rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-braviewgentas01.png)

## Check the downloads

Back on the reconciliation row, choose **PDF** beside **Billed**. Then choose **CSV** beside the same heading. The CSV in this run has two local rows.

![Billed PDF from the practice remittance in Chromium’s PDF viewer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-brarep_msprem.png)

| CSV type | Sequence | Item | Paid (CAD) | Explanation |
| --- | --- | --- | ---: | --- |
| S01 | 0000002 | 00100 | $23.00 | Empty |
| S03 | 0000003 | 00110 | $0.00 | AA |

The local payment rows give **$23.00**. The **$31.50** on the refused line accounts for the difference from **$54.50**. The transferred S00 line did not become a third local payment.

Open **PDF** beside **Summary**. The Summary CSV contains a **Remittance** row and a **Practitioner** row. Adding those two would double the figures in this one-practitioner example.

![Summary PDF with the payee and practitioner totals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-bc-remittance-brarep_mspremsum.png)

**Watch the sequence.** In a separate two-sequence check, **Invoice List** displayed `0000101` where the test expected the newer `0000102`. We could not verify that the link always shows the latest number. Compare the payment date, office number and actual remittance details before relying on it.

[BC billing reports and Teleplan screens](BC-billing-reports) · [See a payment change a BC invoice](BC-payments) · [BC billing in CARLOS](BC-billing)

## Check the result and finish

Compare both lines against the invoice link. Keep the discrepancy open. Do not submit, adjust or reimport a claim.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
