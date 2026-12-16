# Look for records with matching details

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

This small check groups records with the same stored surname, first name and complete birth date. It displays one chart number per group. It never merges anything.

[Download desk-06.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-06.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 06 - Matching details** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 06 - Matching details in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-possible-duplicates-rep06run.png)

## Look at group size first

Both results have **group_size** of one. These are two separate groups. A larger group would show its lowest chart number under **first_chart**. Use the patient search tools to examine individual records within your permissions.

![Desk 06 - Matching details results with first_chart and group_size](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-possible-duplicates-rep06out.png)

The example requires four characters in the year and two in the month and day. Differences in spelling, missing date parts and the database’s comparison rules affect matches. Even an identical name and date can belong to different people.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 06 - Matching details with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-possible-duplicates-rep06xml.png)

</details>

[Find possible duplicates and the consent fields](Duplicate-records-and-consent) · [Find, register or update a patient](Patient-registration)
