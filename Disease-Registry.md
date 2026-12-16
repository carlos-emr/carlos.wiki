# Find a registry entry and read its history

[Home](Home) / [All topics](Contents) / [Chart and notes](Clinical-staff)

The eChart and the report each have a **Disease Registry** link. Start in the eChart to see the entries for the person whose name is at the top. Start in Administration to look across records.

![Disease Registry heading and an existing entry in the chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dq25.png)

![Coding system and quick lists on the left of the registry window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dx01.png)

## Read the row

The right side lists the coding system, code, description, **First Visit**, **Last Visit** and row actions. A quick list on the left offers shortcuts. Selecting a different list changes the offered shortcuts.

![Registry with three separate entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dx06.png)

![A shorter quick list on the left and an existing chart entry on the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dq27.png)

**Update** applies changes to the entry. **Resolve** changes its status. **Delete** asks for confirmation and takes the row out of the active list. Both statuses have their own filters in the report. In the training record, adding the same resolved code again returned its original row to active status.

## A date with no day

The chart can display a partial **First Visit** date. Here the row ending in 401 reads **2019-03**. The report shows **2019-03-01** in **Start Date**. CARLOS stored the month precision along with a date value. Return to the registry row to check how precisely the date was entered.

![Month precision in the registry's First Visit column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dx09.png)

![The same example in the report with a first-of-month date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-disease-registry-dx33.png)

[Find the same three codes in the chart and the registry report](Demo-registry) · [Make a reusable Disease Registry quick list](Registry-quick-lists) · [Why do I get three rows for one person?](Tip-report-counts)
