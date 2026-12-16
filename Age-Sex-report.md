# Read the Age-Sex Report and check one age band

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

This example starts with an empty age band and traces what changes when a single rostered training chart qualifies. You need access to **Administration → Reports → Age-Sex Report**.

## Start with the selection

Open **Age-Sex Report** from the menu to regenerate the report data. Choose **Rostered**, **Not Rostered** or **Total**. Pick a provider, enter the dates under **Service Date-Range** and submit the form.

![Reports menu with the Age-Sex Report link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv02.png)

![Report selection, provider list and date fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv03.png)

![Provider and both dates filled in for the baseline](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv05.png)

The range label can be confusing. The date used for the comparison in this test was the chart's **date joined**. We put the same date in both boxes and kept the provider unchanged for all three runs.

![Initial counts with an empty band](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv06.png)

![Same date range for the second roster selection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv08.png)

![Baseline table before changing the training record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv11.png)

## Check one change at a time

After the training record was added to the selection, we reopened **Age-Sex Report** from the menu and ran the same filters again. The patient was 46 on the day of the test. Find **45–49** on the left. The bar in the example is one person.

![One non-empty band after regenerating the data](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-age-sex-report-rv15.png)

The female count went up by one for **Rostered** and **Total**. **Not Rostered** stayed the same. If you get a different result, compare the selected provider, roster status, dates and when you opened the report.

[Read the two sets of columns on a Visit Report](Visit-report) · [Why are there two status fields?](Patient-status-and-enrolment) · [Run a report and explain the total](Reporting-and-data-quality)
