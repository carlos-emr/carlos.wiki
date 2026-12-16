# Run the same report on two training copies

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day) with **Report** access. [Find the two practice records](Practice-records) and keep their local numbers. A single training installation is enough to try it. There’s no XML to add and no patient set to save.

## First choose the headings

Open **Report → Demographic Report Tool**.

![Report List with Demographic Report Tool below Day Sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onindex.png)

![Blank tool with fields on the left and criteria on the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onplain.png)

Select **Demographic #**, **Last Name**, **First Name** and **City** for output. Under **Last Name** enter `EXAMPLE-` for our pair. Use a prefix shared by your own two fictional records if they differ.

![Four output columns selected on the Ontario practice installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-oncols.png)

![The shared prefix in the Last Name field on the criteria side](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onprefix.png)

## Limit the result to your pair

Scroll down to **Demographic IDs** and enter the two local numbers separated by a comma. Here we used `3017,3059`.

![Ontario practice numbers entered in Demographic IDs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onids.png)

Choose **Run Query**. Leave the patient set field alone.

![Plain Run Query and the separate option to save a set](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-save-buttons-onrun.png)

Scroll to **Search Returned**. Ours says **2**. Check the numbers and names as well as the count.

![Jo and Ari in the two-row Ontario result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onbothcheck.png)

## Compare a different installation

Here’s the tool on the BC copy. We kept the same output columns and surname prefix. We got the numbers from **Search** on that installation.

![The BC copy with the same four output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-bccols.png)

![BC uses local numbers 3090 and 3091 in this exercise](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-bcids.png)

![Two results on BC with the city Practice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-bcbothcheck.png)

A copied list of numbers would be the wrong starting point. The same person in these pictures has a different number on each installation.

## Try it again with one number

Keep just the first ID and choose **Run Query** again. Compare the name on the single row.

![One Ontario result for 3017](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-onsinglecheck.png)

![One BC result for 3090](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-local-pair-bcsinglecheck.png)

Return to **Report**. Nothing has been added to the template library or the patient set list. [Keep a side-by-side tally](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Local-report.pdf).

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)

[Save a group of patients from a report](Patient-sets) · [Yesterday’s two names, today’s one match](Demo-saved-set) · [Take a report into a spreadsheet](Report-exports)
