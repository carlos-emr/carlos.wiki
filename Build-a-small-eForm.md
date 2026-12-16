# Build a small eForm from an empty file

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

You need a text editor, a fictional chart and permission to manage eForms on a training installation. Use a new file ending in **.html**. [Download the finished version](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-slip.html) if you’d like to read the markup beside the pictures.

## Start with one field

Here is the plain version of the first two boxes. The page has one form, a chart tag, an ordinary text box and a submit control. It uses no external script or remote image.

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Desk practice</title></head>
<body>
<form method="post" action="" name="FormName" id="FormName">
  <label for="chartName">Chart name</label>
  <input id="chartName" name="chartName" type="text" oscarDB="patient_name">
  <label for="routeDesk">Desk</label>
  <input id="routeDesk" name="routeDesk" type="text">
  <input type="submit" id="SubmitButton" value="Submit">
</form>
</body>
</html>
```

Open the file locally to check the layout. The browser alone has no chart to supply the name. To follow the remaining steps, use the finished file. It adds a reference, two history fields, a subject and print styling.

## Load the finished example

1. Open **Administration → Forms/eForms → Manage eForms**. Choose **Upload**.
2. Type **Desk slip** under **eForm name**. Keep that spelling for the linked receipt. Add a short description. Leave the patient-independent and latest-only boxes clear for this exercise.
3. Choose **desk-slip.html**, then **Upload**. Search for **Desk slip** in the library.

![Upload controls at the top of Manage eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-starthtml.png)

![The name, description and HTML filename before upload](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-selectslip.png)

![Desk slip found in the library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-finddesk.png)

## Open it on a practice chart

From the Master Record choose **Current eForms → Add eForm**. Type **Desk** in **Search** and select **Desk slip**. Your clinic’s form list may be much longer.

![Desk slip in the list of templates on Jo’s chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-slipapick.png)

![Chart name supplied by CARLOS with the desk and reference fields empty](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-slipaopen.png)

Enter **West desk** and **W-17**. In the bottom subject field type **Training W-17**. Click **Save** once. Reopen **Current eForms** and search for **W-17**. Open the result and compare both stored fields.

![Desk and reference filled in with Training W-17 beside Save](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-slipainput.png)

![Saved slip found by the subject in Current eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-westmatch.png)

![West desk and W-17 still present after reopening](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-westback.png)

[What connects a field to its saved value?](eForm-field-names) · [Follow a reference from a blank slip to a filed PDF](Demo-desk-slips) · [Make a simple form in the Visual eForm Editor](Visual-eForm-editor)
