# Find a consultation and open its attachments

[Home](Home) / [eChart](Patient-chart-and-encounters) / [Consultation directory](Consultation-directory)

There are two handy ways in. **Consultations** in the eChart shows requests for one patient. **Consultations** across the top of the schedule opens the clinic list with provider, team and date filters.

![One patient’s consultation requests with consultant, service, dates and New Consultation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/referrals.png)

*Click a request to open it. New Consultation starts a blank one.*

## What’s in a request?

Click **+** beside **Consultations** in the eChart, or **New Consultation** in the patient’s list. **Service** narrows the choices under **Consultant**. If a name is missing, [see how the directory is set up](Consultation-directory).

![Consultation request form with service, consultant, status options and Manage Attachments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consult.png)

*The left column stays beside the main form. Look there for Status and the attachment categories.*

### The letterhead and fax number

Expand **Letterhead** to see the name, address, phone, fax and account used on the request. **Additional Fax Recipients** has its own name and fax fields and an **Add Recipient** button. As the form points out, the fax goes to the number. The extension isn’t dialled.

![Expanded Letterhead area with the fax account and an extra recipient row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consult-letter.png)

*These fields are tucked between the appointment details and the text of the request.*

### Import text or attach a file

The **Import** button beside a text area opens a list of chart sections. In the picture, **Import** sits at the right of **Pertinent clinical information**. The menu includes Social History, Family History, Reminders and other headings.

![Open Import menu beside a consultation text area listing chart sections](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consult-import.png)

*Import brings chart text into the box. To add a document, use the links on the left.*

Under **Manage Attachments**, choose a category such as **Documents** or **Labs**. The list opens beside a preview. Tick the items and choose **Save and Close** to return to the request.

![Attachment picker with document and lab rows on the left and a preview on the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/attachments.png)

*The attachment picker and the request have separate save controls.*

## Which button saves the request?

| Button | What it does |
| --- | --- |
| **Submit Consultation Request** | Saves the request. |
| **Submit Consultation Request & Print Preview** | Saves and opens the print preview. |
| **Submit And Fax** | Starts the fax step as well. The [fax queue](Fax-setup-and-delivery) shows delivery status. |
| **Update** | Saves changes to a request you’ve reopened, including attachment and status changes. |

On installations using Ocean, an integration can collect and archive queued attachments. Reopen the list to see what’s still queued.

## Which list am I searching?

Here’s the **Consultations** link on the schedule. On this installation the list opened below the main menu. Check **Team**, **Provider**, **Start**, **End** and **Include Completed**.

![The Consultations link beside Msg and eDoc](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-referrals-and-consultations-navtocons.png)

![Team, provider and period filters above the shared list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-referrals-and-consultations-filtercons.png)

![Multiple entries in the schedule’s consultation list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-referrals-and-consultations-bucketcons.png)

Here’s **M → Consultations** for Jo. The heading includes her name. This list has zero rows even though the wider list above has several. The two searches cover different records.

![Consultation Requests for Jo with an empty result table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-referrals-and-consultations-conslist.png)

## Find a request again

Open **Consultations** on the schedule. Check the date basis before widening the range. A request made in December for an appointment in January can appear in different months depending on the date you picked.

![Clinic consultation list showing team, provider, date range, Include Completed and date basis](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consultlist.png)

*If a request vanished after a status change, try Include Completed.*

Open the row to find **Appointment Date**, **Appointment Time**, **Appointment Notes** and **Last Follow Up Date**. **Status** is on the left. A date, a file attachment and the **Completed** status are separate fields. To see a linked document, go back into **Manage Attachments**.

[Consultation preferences](Personal-preferences) · [Programs and waitlists](Clinical-programs-and-waitlists) · [Documents](Documents-and-faxes)

## Find a saved request

- [Read the status letters in Consultations](Consult-status)
- [Find the date, appointment instructions and last update on a request](Consult-dates)
- [Change the choices under Appointment Instructions](Consult-instruction-list)
- [Which clinic is this window using?](Site-filters)
