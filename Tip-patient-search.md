# I know the patient is in CARLOS. Why can’t I find them?

[Quick tips](Quick-tips) / [Patient Search](Patient-registration)

First check the little menu beside the search box. If it still says **Phone**, entering a surname won’t give you the list you expected.

Here’s a **Phone** search for Jo. We entered the digits without spaces. CARLOS put the dashes back in the **Phone** column. A number can be shared, so compare the name and birth date too.

![Phone selected and 6135550124 entered with the formatted number on Jo’s row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-search-by-phone.png)

1. Click **Search** beside **Schedule**. Choose **Name** and enter the first few letters of the family name. Check spelling, spaces and hyphens.
2. Try **DOB yyyy-mm-dd**. A year and month such as `1990-01` can find everyone with that birth month. Add the day to shorten the list.
3. Choose **All** to include inactive records. Check the status on the result row.
4. If you have a number, choose the matching field. **Demographic No**, **Chart No** and **Health Ins. #** search different identifiers.

The coloured **M**, **E** and **Rx** shortcuts open different windows for the same record. If a row points to a linked record, see [merged records](Duplicate-records-and-consent).

![Patient Search set to DOB with just the year and month entered](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-patient-search-set-to-dob-with-just-the.png)

![All search results for the full birth date with the status column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-all-search-results-for-the-full-birth-date.png)

## Same name, different list

We entered **Example-Robin** and clicked **Inactive**. The table has headings but no rows.

![Inactive search for Example-Robin with no matching rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-search-inactive.png)

Click **All** with the same spelling. Look under **Patient Status**. Jo comes back with **AC** on this installation.

![All includes Jo’s active record under the same surname with AC in Patient Status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-search-all.png)
