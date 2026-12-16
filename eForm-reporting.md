# Build a report table from completed eForms

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

The **EForm Report Tool** takes a set of saved forms and makes their fields available as columns in a reporting table. The number on this screen counts copied instances. A patient with several copies can count more than once.

## Create the table

Open **Administration → Forms/eForms → EForm Report Tool** with a reporting administrator’s account on a training installation. Choose **Add New**. Select the source under **Choose EForm**, name the report and check any expiry date. Use **Save**.

![Administration menu with EForm Report Tool](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er01.png)

![Add New window with the eForm chooser, name and expiry date](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er02.png)

![Training report named and ready for Save](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er03.png)

![New table with zero records before Populate](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er04.png)

## Fill it, then mark the latest

Click **(Populate)** on the new row. In our practice run the total went from zero to two. **Last Populated** gained a date. The deleted instance was omitted.

![Two records and the last population time on the reporting row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er05.png)

Click **(Mark Latest)**. Watch **Latest Marked** change to **true**. The total stays at two. CARLOS has flagged the newest instance for each patient. It hasn’t removed older entries.

![Latest Marked is true with the same number of records](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-reporting-er06.png)

## When another copy arrives

Run **(Populate)** again. The training table picked up a third copy and the latest flags were cleared. Run **(Mark Latest)** again if the report depends on those flags. Compare the counts with the original chart list before sharing any output. The reporting table can contain patient information even if its name is entirely generic.

[Count saved copies of one eForm](Report-form-copies) · [Run a report from the Template Library](Report-by-template) · [What connects a field to its saved value?](eForm-field-names)
