# Compare three BC reports for the same day

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day#sign-in) to the BC practice copy. The test account here had several local invoices on **17 December 2026**. Your numbers will differ. The useful part of the exercise is seeing which rows travel from one report to another.

## Start with all the insurers selected

Open **Administration → Billing → Accounting Reports**. Look for **Billing Reports** above the form. **Select Account** and **Report Type** are separate choices.

![Accounting Reports selected in the BC Billing menu](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc03.png)

Choose one practice account, **Invoice**, the same start and end date and **PDF**. Check the boxes across the **Insurer** line, then choose **Create Report**.

![A single day, Invoice, PDF and all four insurer boxes selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc06.png)

The images below show the upper part of the actual PDFs. Read the printed title and dates each time. The first PDF had four invoice lines. The deleted example was absent.

![Invoice Report showing four lines with 230.23 in each total column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc01rows.png)

## Where did the fourth row go?

Keep the account and dates. Change **Report Type** to **Accounts Receivable** and create the report again.

![Accounts Receivable selected for the same account and dates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc07.png)

Find the headings **BP**, **REJ** and **NOSUB**. Those sections contain 20.02, 40.04 and 10.01 respectively. The 160.16 example marked **BAD** in Invoice no longer appears.

![Aged Accounts Receivable grouped into three status sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc02rows.png)

Choose **Rejection**, leaving the other settings alone.

![Rejection in the Report Type selector](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc08.png)

Find invoice **56-56**. It’s the 40.04 entry from the middle section of the previous report.

![One row and a 40.04 total in the Rejection Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc03rows.png)

## Try one insurer at a time

Switch back to **Invoice** first. The boxes on the last line change which rows go into the PDF. Choose **Create Report** after each change.

| Selected on its own | Lines in this practice PDF | Amount |
|---|---:|---:|
| MSP | 2 | 170.17 |
| Private | 1 | 20.02 |
| ICBC | 1 | 40.04 |

With only **MSP** selected, the two rows include both the 10.01 and 160.16 examples.

![Only MSP selected on the Invoice form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc11.png)

![MSP invoice PDF with two lines](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc04rows.png)

Select only **Private**. Find the **Pri** row in the PDF.

![Only Private selected on the form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc15.png)

![One Pri line in the PDF](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc05rows.png)

Now select only **ICBC**. The familiar **56-56** row appears again.

![Only ICBC selected on the form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc17.png)

![ICBC invoice PDF showing one line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-report-pdfs-rc06rows.png)

Those three amounts add up to the four-line Invoice total in this example. **Balance** can change independently. [See the balance discrepancy we found](BC-report-balances) before using this comparison. Close the previews and [log out](Your-first-day#log-out).

[Which BC screen will create this report?](BC-report-chooser) · [When Amount and Balance differ on a BC report](BC-report-balances) · [Does the number on a BC invoice tell the whole story?](Demo-bc-sequences)
