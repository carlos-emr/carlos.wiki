# Take a dashboard total apart and check its CSV

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Opening a second dashboard?** Close the first detail window and try again. [Compare the count with the rows and the export](#why-did-the-second-dashboard-check-stop) if the numbers look different.

**Before you start** · Dashboard access, an existing indicator and a practice provider with detail rows.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open **Dashboard** if enabled. Match the selected provider to your exercise.

You'll need a training dashboard with **Drill Down** and **Export**. Our first example groups three fictional records by status. The second uses the same controls with a different column layout.

## 1. Read the chart

Open **Dashboard** on the schedule. Choose the page name and look at the selected provider. Find the first pie chart. Its blue and red sections account for two records and one record respectively.

![Schedule with Dashboard in the navigation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-dashboard-board01.png)

![Named dashboard available to this login](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-manager-board02.png)

![First indicator alongside two with different counts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-dashboard-board05.png)

Open **options** for the first chart, then **Indicator Info**. Compare the definition with the legend. This one gives **AC** its own group and counts the remaining statuses together.

![Options for the first indicator](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board06.png)

![Definition of the two groups](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board07.png)

## 2. Count the rows

Close the details and use **options → Drill Down**. Check the heading for the provider. Read the last column. There are two **AC** entries and one **IN**. The three chart IDs are different.

![Drill Down with patient ID, last name and status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board08.png)

Choose **Export**. Open the CSV with your spreadsheet's import tool and compare the headings and three rows with the screen. Use **Dashboard** at the top to return to the charts.

![Export and Dashboard above the list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-dashboard-board09.png)

## 3. Check the column boundaries

Here's a second run with names, email and address added to the indicator. Open **options → Drill Down** again.

![Second training dashboard with one indicator](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-dashboard-dv01.png)

![Options for the second chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-dashboard-dv02.png)

![Three records including an accented name and a two-line address](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-dv03.png)

After exporting, check that **Zoë** keeps its accent, the quote inside the second name survives and the two address lines share one cell. Count records in the spreadsheet. Counting raw lines of text gives a different answer for this file.

[Read the definition behind a dashboard number](Dashboard-indicators) · [Take a report into a spreadsheet](Report-exports) · [Name a dashboard and control its menu entry](Dashboard-manager)

## Check the result and finish

Read the downloaded file locally. Compare the data rows with the details, exclude the header and remove the training file when finished.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)

## Why did the second dashboard check stop?

In our first browser test, reopening the dashboard left the test waiting for another window. We closed the old dashboard before opening it again on a separate run. With the practice template set to include the whole test group, the result showed **three Active and two Not active**. See which provider is selected before comparing totals.

![Practice dashboard with the provider selector above three indicator panels](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-numericmain.png)

Opening the details gave **five** practice rows. The CSV contained the same five identifiers and statuses. We checked both the **all** and wildcard defaults on this template.

![Five matching fictional records in the dashboard details with export controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-numericdetail.png)

After **Change Dashboard Provider**, the selected provider had **one Active and one Not active**. A changed provider can explain why the next count looks different.

![Provider selected above the dashboard after the count changed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-numericsecond.png)

**For contributors.** The [original test](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/dashboard-display-playwright-checks.js) also compares serialized text. The returned counts used **3.0** and **2.0** where it expected **3** and **2**. In a focused check we closed the old window and compared numeric values after parsing. The details, export and provider switch passed that check. The original test still needs attention.
