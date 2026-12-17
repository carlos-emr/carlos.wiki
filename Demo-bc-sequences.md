# Does the number on a BC invoice tell the whole story?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day#sign-in) to a BC training copy with billing access. You’ll need two fictional invoices with detail lines already present. You can also follow the pictures. The numbers here belong to this one local exercise.

## Find the two numbers

Open **Search → Master Record → Invoice List**. Check the demographic number, then read **Invoice #** and **Seq #** side by side. Our test record was **3101**.

![Invoice 52 beside 0000101 and invoice 53 beside 0000201](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-sequences-rseqall.png)

The two links lead to different details. Use the sequence link, leaving the selection boxes and action buttons alone.

## Open 0000101

Keep the list open. In the new window read **Office No** at the far left. Ours was **0000052**. The last two digits match invoice 52. Now check the count at the bottom.

![Office number 0000052 with one row for 33.70 and the message 1 Record found](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-sequences-rseqfirst.png)

We saw **1 Record found.** The row showed 33.70 billed, 33.70 paid and **AA**. The number on the left of this window is an **office number**. Return to the list for **Seq #**.

**Open issue on this build.** The [local test data](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/billing-bc-claim-remittance-lines-playwright-checks.js#L53-L57) supplied two lines for this first invoice. The test expected the higher sequence **0000102** on the link. It found **0000101** again on a repeat run. In a separate check we opened the link. The second test line, for 15.00 with explanation **BG**, wasn’t visible in that window.

## Return to the list and open 0000201

Compare **Office No** and the amount with the other window. Here the office number ends in **53**. This time we expected one line and saw one, for **45.00** with **AB**.

![Office number 0000053 with a single 45.00 detail line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-bc-sequences-rseqsecond.png)

| Invoice | Seq # in the list | Sequences in the practice data | Lines visible in the window |
|---|---|---|---:|
| 52 | 0000101 | 0000101 and 0000102 | 1 of 2 |
| 53 | 0000201 | 0000201 | 1 of 1 |

## Can I see the difference again?

We repeated the two-invoice check with the same line values on a fresh pair. CARLOS assigned new invoice numbers. Use **59** and **60** for these pictures.

![Invoice List showing sequences 0000101 and 0000201 for the second pair](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-rseqall.png)

**Invoice 59.** The link still read **0000101**. The test expected **0000102**. Opening the link showed office number **0000059** and a single line with **00100**, **33.70** billed, **33.70** paid and explanation **AA**.

![Office number 0000059, explanation AA and one record found](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-rseqfirst.png)

The practice data also included **00110**, **15.00** billed, **0.00** paid and **BG**. That second line wasn’t visible in the window. We checked the row count as well as the link.

**Invoice 60.** The link read **0000201**. Office number **0000060** showed **45.00** billed and paid, explanation **AB** and one line. Those values agreed with the test.

![Office number 0000060 with one matching line for 45.00 and AB](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-rseqsecond.png)

Both runs used local practice entries. The first result is still open. Confirm the intended rule for multiple sequences before using the visible line count as a total.

If you need to report the discrepancy, preserve the leading zeroes and describe the two screens separately using a practice example. Close the detail window and [sign out](Your-first-day#log-out). No payment or submission was made.

[Read a BC invoice row from left to right](BC-invoice-columns) · [How did one BC invoice become three?](Demo-bc-filters) · [Compare three BC reports for the same day](Demo-bc-report-pdfs)
