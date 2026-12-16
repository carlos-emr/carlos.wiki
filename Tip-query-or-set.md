# Is a saved query the same as a patient set?

[Quick tips](Quick-tips) / [Patient sets](Patient-sets)

A **saved query** keeps the search conditions. A **patient set** keeps the records returned by a run.

Imagine a search for a fictional surname returns two people on Monday. Save the query and create a patient set. On Tuesday a third fictional record matches. Run the saved query again and it can return three people. The set you made on Monday still identifies the original two.

| To find | Open |
| --- | --- |
| Your search fields and conditions | **Report → Demographic Report Tool → Load Query** |
| A set made with **Run Query And Save to Patient Set** | **Administration → Data Management → Demographic Export** |
| A spreadsheet you downloaded | Your browser’s download list |

### Which name goes in which box?

At the top of **Demographic Report Tool**, the list beside **Load Query** holds the saved searches. Our training copy has **Local Test - Basic Demographics**.

![Saved query selector beside Load Query and manage](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-load-query.png)

At the bottom, **Query Name** sits above **Save Query**. In this example we’ve typed **Desk practice** in the other box, below **Run Query And Save to Patient Set**. [See the two rows that came back](Reporting-and-data-quality#try-a-report-with-two-known-records).

![Two numbers in Demographic IDs beside Run Query and an example set name below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-report-id-criteria.png)

A downloaded file contains the output from the time it was created. [Compare saved and exported results](Report-exports).

![Patient Set selector above the provider list and export categories](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-patient-set-selector-above-the-provider-list-and.png)
