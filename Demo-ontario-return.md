# Follow Ontario invoice 25 from the return to Edit

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Ontario beta 11 practice copy · Ontario billing report access and a previously loaded practice return.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Find the local return under **Administration → Billing**. The number 25 belongs to this example.

The total on the return is **$34.70**. We invoiced **$56.40**. Where is the difference? Start with the two billing numbers.

This exercise uses a generated historical return, a separate error file and two disposable invoices. No claim was sent. Read along from **Billing Reconciliation** if your account only views returns. Upload, Settle and Save change stored records.

## Find the return

In **Administration → Billing**, **Upload MOH files** is where the training return was loaded. The file field still says **Select diskette**. For a return already listed, go straight to **Billing Reconciliation**.

![Ontario Upload MOH files page with the synthetic return selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-ora04.png)

Compare the **Read Date** with **Payment Date**. We loaded a file dated June 2004 in December 2026. The row has **2/2**, **34.70** and separate **Error**, **Summary** and **Report** links.

![One payment row with the three report links and Settle](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-ora05.png)

## Read across the Summary

Choose **Summary**. Match **Billing No** first. The claim number is a different column. Invoice **25** ends in a two-letter explanation.

![Summary with invoices 24 and 25, their claim numbers and the two amount columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-orasummary.png)

| Billing No | Invoiced | Paid | Difference |
| --- | ---: | ---: | ---: |
| 24 | $34.70 | $34.70 | $0.00 |
| 25 | $21.70 | $0.00 | $21.70 |
| **Total** | **$56.40** | **$34.70** | **$21.70** |

Return to the row and click **Error**. One line remains. Read **25**, **A001A**, **21.70**, **0.00** and **AD** across that line. These are values from the fictional file.

![Error report narrowed to the unpaid line for invoice 25](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-oraerrors.png)

**Report** opens a different view. The cheque amount is **34.70**. Below it are balance, transaction and message sections. Use **Summary** again when you need the individual invoices.

![Total cheque amount and the sections under the return’s Report link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-orareport.png)

## What changed after Settle?

Our test used **Settle** on this practice return. On reloading, the action disappeared and **S35** remained. The two invoices did not acquire the same status.

![Reconciliation row after the Settle action](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-ora19.png)

Open the patient’s **Master Record → Billing History**. Invoice **24** says **Settled**. Invoice **25** still shows **Submitted OHIP**, with one unit and a fee of **21.70**.

![Billing History for the practice patient after settlement](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-orahistory.png)

## Trace a local edit

Choose **Edit** on row **25**. Check the invoice number in **Billing Correction** before reading the fields below it.

![Billing Correction opened from the unpaid row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-orainvoice.png)

To make a saved edit easy to spot we changed the training quantity from one to two. The figures are arbitrary. This exercise does not interpret **AD** or prescribe a billing correction.

![The practice line with two units before saving](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-oraedit.png)

The test used **Save&Correct Another**. The empty invoice lookup afterward is easy to mistake for a missing invoice.

![Billing Correction reset to an empty lookup after the save](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-orasaved.png)

Reopen **Billing History**. Invoice **25** now shows **× 2** and **43.40**. Invoice **24** still shows **34.70**. We opened Edit again and verified the stored quantity was two.

![The same invoice numbers after the local edit with the second fee changed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-ontario-return-oraafter.png)

The original return describes the earlier claim. It still accounts for the **$21.70** gap in that file. We did not submit the changed invoice or import a later decision. If the amounts on your two screens differ, compare the invoice number, service date and last update before interpreting the total.

[Where did the rejected claim go?](Ontario-returns) · [Correct a saved Ontario invoice](Ontario-invoice-correction) · [Find an Ontario invoice, payment or statement](Ontario-billing-reports)

## Check the result and finish

Match the invoice and the signed amounts. Leave Edit without saving. Keep real billing connections off.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
