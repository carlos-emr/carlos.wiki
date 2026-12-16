# Read the definition behind a dashboard number

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

Open **Dashboard** on the schedule and choose a named page. The name at the top identifies the dashboard. Look at the provider selector as well as the indicator title. Two panels can be on the same page and have different definitions.

![Training dashboard with three indicators and one provider selector](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board03.png)

## Find out what is counted

Open **options → Indicator Info** under the indicator you're reading. Look for the description and query. Our first chart divides stored patient statuses into two groups. The other two indicators on this screen use different selections.

![Indicator menu underneath the first chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board06.png)

![Indicator Info with a description and the definition used for the count](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board07.png)

Close the information window. Use **Drill Down** to inspect individual rows. Our example has a **Status** column. Another dashboard in the same release lists contact fields. The columns come from the indicator you opened.

![Status entries behind the first chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-board08.png)

![A separate indicator with a different set of columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-dashboard-indicators-dv03.png)

For a count you can reproduce, keep the indicator name, provider and filter selection together. If you switch providers or open another window, check those three details again before comparing the lists.

[Take a dashboard total apart and check its CSV](Demo-dashboard) · [Name a dashboard and control its menu entry](Dashboard-manager) · [Take a report into a spreadsheet](Report-exports)

## A total of three. Which three?

We opened a training dashboard with a single provider selected. This **Patient status** indicator counts records for the selected provider. It has no date or site filter. For an indicator with dates or sites, record those choices as well. In a shared dashboard the heading over the panel matters.

![Practice dashboard with three panels under one provider selection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-dashboard-indicators-dash04.png)

Open **Indicator Info** on the panel you're checking. Look for what puts a row in each slice. In this definition, two rows had status **AC**, and one had a different status.

![Indicator Info with the provider condition and the two status groups](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-dashboard-indicators-dash08.png)

Choose **Drill Down** for that panel. Our detail window opened and showed three distinct IDs. At the top of the results, the **Last Name** text looks almost identical on every row. Use the first and last columns together.

![Details with two AC rows and one IN row in the training check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-dashboard-indicators-dash09.png)

Check whether the table has a search term or a column filter before reading the count. Leave them clear for a comparison with the original panel. Choose **Export** in the details window.

![Patient Id, Last Name and Status with the export control above the results](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-dashboard-indicators-dashview.png)

The downloaded CSV had one header and **three** data rows in the order displayed. We compared the complete CSV with the stored result. The three practice IDs ended in **192**, **193** and **194**, with statuses **AC**, **AC** and **IN**.

That check covered the selected-provider panel. A separate attempt to open a second dashboard with a clinic-wide default timed out. It doesn't establish that reopening every saved filter works. If a detail window appears to be missing, [check the windows already open](Tip-chart-window) before comparing another panel.
