# Find blank phone or email fields

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

You can count missing information without displaying anyone’s address or number. This example shows a chart number and two field labels.

[Download desk-08.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-08.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 08 - Contact gaps** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 08 - Contact gaps in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-contact-gaps-rep08run.png)

## Look for Blank and Present

In chart **3017** the main phone field has a value and the email field is blank. Chart **3059** has two blanks. Open each Master Record and compare those two boxes.

![Desk 08 - Contact gaps results with chart and phone_field and email_field](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-contact-gaps-rep08out.png)

The query treats spaces and empty fields alike. It leaves out records with values in both boxes. It does not inspect alternate numbers, verify an address or check electronic communication consent.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 08 - Contact gaps with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-contact-gaps-rep08xml.png)

</details>

[Change a phone number and find the previous one](Patient-contact-and-follow-up) · [Find possible duplicates and the consent fields](Duplicate-records-and-consent)
