# Open the correction and go back to the original

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Ontario beta 11 practice copy · A sample original and a correction linked to the same patient.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Inbox → Search**. Use the pictures unless you have a matching version fixture.

Two rows have the same patient and date. The clues are the time, the letter in **Report Status** and the version link inside the report.

We used two synthetic messages with one accession, **LUE9F9C033**. The second arrived after a training account had acknowledged the first. The exercise follows CARLOS’s links and display labels.

## Before the correction

In **Inbox → Search**, select **All** and restrict the search to the fictional patient. At this point there is one row. Its **Date of Test** is 10 March 2026 at **08:00** and **Report Status** is **F**.

![The first Inbox search before the second file was loaded](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview1.png)

Open that row. Compare the header, service time and accession. There is only one version at this stage.

![The original report with its accession and 08:00 service time](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview2.png)

## After the correction

The second file has the same accession and a **12:00** time. Run the same **All** search. Read the rows individually.

![Two rows with the correction at noon and the original at eight](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview3.png)

| In this test | Date of Test | Report Status | Ack # |
| --- | --- | --- | --- |
| Correction | 12:00 | C | 0 |
| Original | 08:00 | F | 1 |

Open **12:00**. Find **Version** above the details. The links now include **v1**, **v2** and **All**. Check that the displayed version is **v2**.

![Corrected report selected with version links and its own review status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview4.png)

## Go back and forth

Choose **v1**. The time returns to **08:00**, the code is **F**, and the earlier acknowledgement belongs to this version.

![Original selected from the version links with its existing acknowledgement](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview5.png)

Choose **v2**. It returns to **12:00** and **C**. The account shows **Not Acknowledged** on this version. Following the links left those saved states unchanged.

## Which one opens from eChart?

Open the same chart and find **Lab Result**. CARLOS showed one current entry for this accession.

![A single current link under Lab Result in the training eChart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview7.png)

Open that entry. The check followed the chart link back to **v2**. Compare the accession, noon timestamp and C code. You can go back to **v1** from here too.

![The chart link arriving on the noon correction](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-verview8.png)

**Only seeing one row?** Check **New**, **Acknowledged** and **Filed** in the Inbox search. Those filters can separate versions. In a second, three-version fixture we opened the older filed row and verified its own report ID. This last picture is from that separate case.

![Filed filter in the separate three-version exercise](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-report-versions-labv12.png)

For a missing history link, record the screen you started from, the time and the selected version in the clinic’s secure support system. Keep the contents out of public issue reports.

[Find an incoming report in the Inbox](Laboratory-results-and-reports) · [One report, two Inboxes](Demo-two-inboxes) · [Where is the previous version of an HRM report?](Tip-earlier-report)

## Check the result and finish

Reopen the history and compare both timestamps. Return to the list without changing routing.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
