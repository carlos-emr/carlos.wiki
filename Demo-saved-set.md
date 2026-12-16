# Yesterday’s two names, today’s one match

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Ontario beta 11 practice copy · Reporting access and [two known local IDs](Practice-records).

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Choose **Report → Demographic Report Tool**. [Run the query without an upload](Demo-local-pair) first.

A report found Jo and Ari. The next time we ran the same search we got Jo alone. Was Ari still in the patient set? We kept the two record numbers so we could tell.

## Choose the columns and the criteria

Open **Report → Demographic Report Tool**. Select **Demographic No**, **Last Name**, **First Name** and **City** as output columns. Use **EXAMPLE-** as the last name prefix.

![The column choices and the last name condition on opposite sides of the report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setcols.png)

Here we also entered `3017,3059` in **Demographic IDs**. Those are the two records on our demo. Use the IDs from your own practice copy. Click **Run Query**.

![Two demographic IDs in the criteria above the query buttons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-settwoask.png)

## Give these two records a name

The query keeps its conditions after running. Enter **Desk pair** beside **Run Query And Save to Patient Set**. Choose that button. Scroll down to **Search Returned**.

![Desk pair entered beside the patient set button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setcreatedask.png)

![The saved run showing two results with different record numbers and a blank City for Ari](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setcreated.png)

Open **Administration → Data Management → Demographic Export** and select **Desk pair**. This tells you the name is available. You can leave the export page here.

![Desk pair offered in the Patient Set selector](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setoffer.png)

## Run the original search again

In the disposable database we changed Ari’s fictional surname from **EXAMPLE-BROOK** to **PRACTICE-BROOK**. The record number stayed **3059**. We restored the test name afterward. No edits are needed to follow the pictures.

![Ari’s Master Record with the temporary practice surname](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setname.png)

Back in the report tool, leave **EXAMPLE-** and both IDs in place. Use **Run Query** by itself. This time **Search Returned** says **1**. Jo’s surname still starts with EXAMPLE-. Ari’s no longer does.

![One result on running the original conditions again](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setone.png)

Return to **Demographic Export**. **Desk pair** is still on the list. How many people does it contain?

### Following along with different numbers?

Use [the built-in report](Demo-local-pair) for the query and search for the set name in Demographic Export. The XML below deliberately fixes the two numbers in our original example. Don’t use that template to infer who is in your own set. [Find an already installed copy by title](Demo-template-search).

## Check the membership and CSV

We used [this small report template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-pair.xml) in **Report By Template**. It reads the two training IDs from the saved set and checks their current names against the prefix. It deliberately limits the output to these specific fictional records. On another database you may get no rows.

With template administration access, review the XML and choose **Add Template**. Select the file and click **Upload & Add** once.

![The Desk pair XML selected on Add Template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setxml.png)

![The template upload confirmation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-cookbook-rep06feedback.png)

Open **Desk pair - check membership** in the library and choose **Run Query**.

![The membership report ready to run](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setrun.png)

![Two members with Yes for Jo and No for Ari in matches_now](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-setcsv.png)

Choose **Export to CSV**. Here is the file we got. Three lines include the header.

![Downloaded CSV with two adjacent commas representing the missing city](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-saved-set-rptcheck.png)

| Record | Still in Desk pair | Matches the prefix now | City in CSV |
| --- | --- | --- | --- |
| 3017 · Jo | Yes | Yes | Ottawa |
| 3059 · Ari | Yes | No | Empty |

The set holds **record numbers**. The names and cities displayed here came from the records as they were when we ran the membership report. The adjacent commas on Ari’s line preserve the empty City field, so **No** stays in the last column. [Compare the sample CSV](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-pair.csv).

**Seeing something else?** Check the exact set name, whether a previous set already used that name, the two IDs and the results limit. **Save Query** keeps search conditions. It serves a different purpose from saving the returned members.

[Save a group of patients from a report](Patient-sets) · [Is a saved query the same as a patient set?](Tip-query-or-set) · [Twelve reports you can run in a practice clinic](Report-cookbook)

## Check the result and finish

Check the set name and query count separately. Restore any changed fictional surname. A saved set persists.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
