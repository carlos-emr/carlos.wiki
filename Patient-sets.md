# Save a group of patients from a report

[Reports](Reporting-and-data-quality) / [Demographic export](Data-import-and-export)

**Practice demo** · [Rerun the search and check both names in the CSV](Demo-saved-set)

You’ve run a demographic report and want the same people available by name on the export screen. Which Save button do you need?

| Choose | What goes on file | Where you’ll find it |
| --- | --- | --- |
| **Save Query** | The fields and conditions for this search | **Load Query** in the report tool |
| **Run Query And Save to Patient Set** | The records returned by this run, grouped under a name | **Demographic Export** in Administration |

![Saved queries, output columns and search criteria in the Demographic Report Tool](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-saved-queries-output-columns-and-search-criteria-in.png)

## Start with one fictional record

Open **Report → Demographic Report Tool**. Tick **Demographic No**, **Last Name** and **First Name** in the columns list. Enter `EXAMPLE-ROBIN` on the criteria side. In this training installation Jo’s demographic number is `3017`. We entered that number in **Demographic IDs** as well. Use your own fictional record’s number when you try it. **Run Query** shows the matching rows under **Search Returned**.

The checkbox for a number puts that number in the output. The box for demographic IDs on the criteria side narrows the search. It’s easy to tick a column and wonder why everyone is still in the results.

![Three output columns checked and the fictional surname in the criteria](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-three-output-columns-checked-and-the-fictional-surname.png)

![The demographic number criterion and the two query buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-demographic-number-criterion-and-the-two-query.png)

## Give the set a short name

Type a name such as `DemoDec` in the set name box. Use **Run Query And Save to Patient Set**. CARLOS runs the search as part of that button. The name identifies this set in another window, so keep patient details out of it.

**Why is the last letter missing?** We tried `Office training group` on the demo. That’s 21 characters. This installation stores 20, so the list showed `Office training grou`. Put the part that makes a name unique near the beginning. `DecOffice` and `JanOffice` are easy to tell apart.

![One matching record and a set name entered below the query buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-one-matching-record-and-a-set-name-entered.png)

## Look for the set again

With export access, open **Administration → Data Management → Demographic Export** and look for the name in the list of patient sets. You can check the name here without creating an export file.

A saved query can produce different rows the next time you run it. A saved set records membership from the run that created it. To see the query definition again, go back to the report tool and load the saved query.

![Saved set offered in Demographic Export](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-saved-set-offered-in-demographic-export.png)

*Only the first 20 characters were stored in this example. Look for **Office training grou**.*

[Report by Template](Report-by-template) · [Use a spreadsheet export](Report-exports)
