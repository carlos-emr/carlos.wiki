# Read the status letters in Consultations

[Home](Home) / [All topics](Contents) / [Front desk](Office-staff)

## A row has changed status. Is the file still attached?

Use the actual request to answer that question. A letter in the status column says little about the contents of **Manage Attachments**. Here the synthetic file has a distinctive ending, `specialist-reply`. All these screens are inside CARLOS.

1. Open **Consultations**. Match the record, request date and service before opening the row. Keep the list handy if there is more than one request.

![Consultation list with the training request before opening it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons16.png)

2. In the saved request find **Manage Attachments → Documents**. In this run the practice file was already in the chart. The request's Documents line was still empty.

![Saved consultation with the attachment groups near the top](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons19.png)

3. Open the document chooser. Read the description and date. The preview on the right starts empty. Click the item to preview it. The checkbox controls selection.

![Document chooser with a single specialist-reply entry and an empty preview pane](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons20.png)

![Checked practice attachment before Save and Close](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons21.png)

4. Choose **Save and Close**. Check that the name is now against **Documents**, then use **Update** on the request. Closing the chooser and updating the request are two different actions.

![Request with specialist-reply beside Documents after closing the chooser](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons22.png)

5. Reopen the request through the same training chart. Our check found the same attachment on the saved request. The chart also listed the source under Documents.

![Chart with the practice reply in the Documents list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-consult-status-cons25.png)

This was a local attachment check. The name in this list doesn't establish delivery to another system. If you only need to interpret the status letters, use the table below.

Open **Consultations** on the schedule and look at the first column. If a request seems to be missing, check **Select Team**, **Provider**, the date range and **Include Completed**. The date selector lets you choose **Referral Date** or **Appt. Date**.

![Consultation list with the status column and two date choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct01.png)

## Match a letter to a button

Open a row to see the words in full. Here's how the native CARLOS request appeared as we changed one test record.

| List | Status in the request |
| --- | --- |
| ND | Nothing |
| SR | Pending Specialist Callback |
| PR | Pending Patient Callback |
| DONE | Completed |

![Native request with its four status choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct05.png)

![Pending Specialist Callback selected before Update](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct06.png)

![SR at the start of the saved row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct08.png)

**Update** saves the selection. Closing the window over an unsaved choice leaves the previous status in place. Return to the list and run the search again. Look at the patient, service and date as well as the letters.

![Reopened request before selecting the next status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct09.png)

![PR in the first column for the same request](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct12.png)

## Find a completed row again

With **Include Completed** cleared, changing the status to **Completed** takes the row out of the search. Check the box and repeat the search to see **DONE**.

![Request before choosing Completed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct13.png)

![Search controls with Include Completed available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct16.png)

![Completed row visible after widening the search](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-consult-status-ct18.png)

An imported request may have a different set of buttons. The read-only electronic referral in this test offered **Booking Confirmed** and had no local save action.

[Find the date, appointment instructions and last update on a request](Consult-dates) · [Find a consultation and open its attachments](Referrals-and-consultations) · [Which clinic is this window using?](Site-filters)
