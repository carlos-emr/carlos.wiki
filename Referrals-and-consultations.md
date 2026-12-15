# Create a consultation and track the reply

[Home](Home) / [Clinical staff](Clinical-staff) / [Team coverage](Follow-up-and-team-coverage)

A referral can have a saved request, a fax receipt, a booked appointment and a returned report. Check each separately. For example, a specialist may have received the request but still be waiting for the patient to arrange a date.

<details>
<summary>Show a patient’s previous consultation requests</summary>

![A patient’s consultation requests with consultant, service, dates and New Consultation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/referrals.png)

*Look for an existing request for the same service before starting a new one.*

</details>

## Prepare the request

1. Check the eChart header and choose **+** beside **Consultations**, or open the patient's consultation list and select **New Consultation**.
2. Choose the service, then the consultant. Confirm the directory entry and actual destination. Review letterhead, referring provider and contact information. Enter the clinician's reason and urgency.
3. Review imported chart text and medications before including them. Under **Manage Attachments**, select the intended records, then **Save and Close**. Verify patient, date and page count for each selection.
4. **Submit Consultation Request** saves the request. **Submit Consultation Request & Print Preview** or **Submit And Fax** starts an additional output step. If using **Add Recipient**, check every copy recipient again on the cover page. Cancel the output if an attachment or address is incorrect.
5. Reopen the consultation list and find the saved request before retrying a failed print or transmission. For fax, check [delivery status](Fax-setup-and-delivery). For an Ocean workflow, check the attachment list afresh. The integration can collect queued attachments once and archive them.

![Consultation request form showing the referral fields, status options and Manage Attachments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consult.png)

*Check the attachment list before choosing an output. · Beta11 demo*

![Add Attachment window showing documents and labs beside the preview area and Save and Close](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/attachments.png)

*Preview the item, confirm its date and patient, then select it. Check the attachment list after Save and Close.*

## Record a booking

Open **Consultations** from the schedule and locate the request. Match the consultant, patient and original referral date. Enter the appointment date, time and instructions when confirmed. Review **Last Follow Up Date** and **Status**, then **Update**. Reopen it to check the stored values. Document patient notification through the clinic's [contact process](Patient-contact-and-follow-up).

When the appointment is undecided, record the actual booking state. Keep the required follow-up visible to the right person. An entry on the consultation list does not by itself create a patient contact record.

![Consultation list with team, provider, date range, Include Completed and date basis filters](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/consultlist.png)

*Check whether the search uses referral or appointment dates. · Beta11 demo*

## Match a reply and close the loop

1. Confirm the incoming report's patient, specialist, service date and request. File it in the correct patient's documents. Resolve ambiguous matches before attaching it.
2. Open the original request, choose **Manage Attachments**, select the reply, **Save and Close**, then **Update**. Reopen the document from the request to check the connection.
3. Record clinical review and any remaining actions in their intended locations. Once the referral meets the clinic's completion criteria, select **Completed** and **Update**.
4. Use **Include completed** to find the closed request again. If a referral is missing, widen the date range and check service filters, including referrals to retired services, before creating another request.

[Review results](Laboratory-results-and-reports) · [Follow-up tasks](Messages-and-ticklers) · [Correct an entry](Chart-corrections)

[Clinical programs and waitlists](Clinical-programs-and-waitlists)
