# Will an older eForm still open?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Two isolated form libraries, a fictional chart on each and import access.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Download the [complete Desk mark ZIP](Practice-files#try-a-transfer-or-a-setup-check) and keep it zipped for **Import**.

Try a small form you can recognize at a glance. **Desk mark** has a green header, a chart name supplied by CARLOS and a code you enter yourself. It uses two conventions from older forms, the `oscarDB="patient_name"` field and the `${oscar_image_path}` image reference described [in the image guide](eForm-images).

We imported a newly written ZIP into two separate beta 11 practice clinics. This checks the form library. For a database and its existing answers, use the [migration checks](Migrating-from-OSCAR19).

## Start with a copy you can open again

1. In a training library, import [Desk mark complete (ZIP)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-mark-complete.zip). Leave the ZIP intact. [See both import screens](eForm-images).
2. Open **Add eForm** on a fictional chart. Search for `Desk mark`. Our list also has a deliberately incomplete copy for the image exercise.

![Add eForm filtered to the two Desk mark packages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-imgchoices.png)

3. Choose **Desk mark complete**. Look for three things. The green **TRAINING DESK** image loads. The name belongs to the open chart. The code box starts empty.

![Jo's name populated by the form with the training header above it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-imgcomplete.png)

4. Type an unmistakable code. We used `Maple 12` and put `Header review 12` in the subject in the lower toolbar. Choose **Save**.

![Filled Desk code and subject before saving in the first clinic](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-imgfilled.png)

5. In **Current eForms**, follow the saved row. Opening the template again from **Add eForm** starts a new instance.

![Current eForms with the saved Desk mark complete entry](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-imgfiled.png)

![Saved form opened again with Maple 12 retained](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-imgagain.png)

## Open the same template in the receiving clinic

We took the **same ZIP**, without exporting the patient, and imported it in a separate BC training library. The library reported the import and the chart picker offered the form.

![Completed import on the second installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-completebdone.png)

![Second clinic's Add eForm list with the two training choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-bimgchoices.png)

The next picture is the useful comparison. This is a different training chart. Its own name is filled in. There is no Maple 12 here.

![Form on the second clinic's record before any code was typed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-eform-images-bimgcomplete.png)

We saved `Maple 14` under a different subject, closed the window and found the filed row.

![Second clinic's saved instance under Current eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-bimgfiled.png)

![Reopened form on the second clinic showing Maple 14](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-older-form-bimgagain.png)

| Compare | First clinic | Second clinic |
|---|---|---|
| Header | 250 pixels wide | 250 pixels wide |
| Name on first open | From Jo's chart | From the second test chart |
| Code on first open | Empty | Empty |
| Code after saving and reopening | Maple 12 | Maple 14 |

**What did the ZIP carry?** The layout and its bundled image. The saved answer stayed with its chart. This example exercises one field binding and an image. A form that also loads scripts, references other forms or asks for a particular measurement needs its own check. Keep the old saved instance available for comparison.

[Try an older eForm on a CARLOS training chart](Test-an-imported-eForm) · [Where did the form background go?](eForm-images) · [My form looks right on screen. What about the PDF?](eForm-print-checks) · [One reference, a saved form and a PDF](Demo-receipt-check)

## Check the result and finish

Find the template and its image at the destination. Check the previously saved response on the source chart separately.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
