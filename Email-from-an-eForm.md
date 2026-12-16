# What to check in the CARLOS email window

[Home](Home) / [All topics](Contents) / [Inbox](Laboratory-results-and-reports)

The **Email** control on an eForm opens a separate composer. The chart, outgoing account and form can each contribute something to this window. The following examples use fictional addresses and an isolated mail server.

![Email among the controls on the eForm](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-em01.png)

![Composer with the recipient and sender on opposite sides](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-em02.png)

## Check the top of the window

Read the patient name, each **Email(s)** entry and **Electronic Communication Consent**. The red cross removes an address from the draft. If CARLOS finds text it can't use as an address, it can display a warning and leave that text out of the recipient list. Check the underlying [Master Record](Master-Record-fields) separately.

![Warning about an entry in the email address field](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-ec13.png)

![Composer after the warning closes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-ec14.png)

Choose the **Sender** under **From**. If the expected account is missing, see [outgoing email setup](Outgoing-email).

## Check the message and the copy

The composer marks **Subject** and **Body** as unencrypted. Keep identifying information out of both. When **Encryption** is on there are separate controls for **Encrypted message** and **Encrypt Attachments**. Read the options in the current window before sending.

![From, Subject and the warning above the body](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-em03.png)

Scroll down to **Additional options**. **Do not add to patient chart** and **Chart as new note in patient's chart** control the chart copy. Look under **Attachments** for the file and size. Use **Cancel** to leave without sending.

![Chart options, attached PDF, Cancel and Send at the bottom of the composer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-bottom.png)

[Follow a test email from the form to the delivery log](Demo-email) · [Find a missing sender and review failed emails](Outgoing-email) · [Does SUCCESS mean the person read my email?](Tip-sent)
