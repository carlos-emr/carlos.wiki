# Export a Provider Service Report by month

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Open **Administration → Reports → Provider Service Report**. This export uses encounters in programs of type **bed** or **service**. It breaks down unique encounters with a provider by month and over the interval.

![Provider Service Report with the month format beside the controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-provider-service-report-rv54.png)

## Choose the last month you want to include

Enter **Start Date** and **End Date** as **MM/YYYY**. The end month is included. For one month, type the same month twice. The deliberately old dates in the training clinic keep this example separate from its other records.

![Month picker for the end of the report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-provider-service-report-rv55.png)

![A single month entered at both ends of the range](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-provider-service-report-rv56.png)

Click **Export**. Open the downloaded CSV and compare its range with your entries. For the second test we kept the first month and moved the end forward one month. The export labelled both months and included the later records.

![Choosing the next month in the second test](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-provider-service-report-rv60.png)

![A two-month interval ready to export](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-provider-service-report-rv61.png)

If you need visit-type columns or billing totals, see the [Visit Report](Visit-report). If your spreadsheet changes the dates, use its text import controls and keep the original CSV for comparison.

[Read the two sets of columns on a Visit Report](Visit-report) · [Take a report into a spreadsheet](Report-exports) · [Find a program, a referral or a waitlist](Clinical-programs-and-waitlists)
