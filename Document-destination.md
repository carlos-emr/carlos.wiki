# I have a PDF. Which window should I check?

[Home](Home) / [All topics](Contents) / [Inbox](Laboratory-results-and-reports)

Start with the button someone used. “I sent the file” could mean three different things in CARLOS.

| Where they started | Where to look first | What you can check |
|---|---|---|
| Inbox → Doc Upload | The destination and recipient chosen in the uploader | The matching item in the receiving list |
| Msg | The received message | The subject and attachments inside it |
| Master Record → Documents | The same record’s Documents list | Description, date and the file that opens |

## If they chose Doc Upload

From the schedule open **Inbox → Doc Upload**. You can compare destinations before choosing a file. **Pending Docs** showed both **Send to Provider** and **Queue**.

![Pending Docs with Send to Provider and Queue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-freshpend.png)

When we changed **Destination** to **Incoming Docs**, the form offered **Queue** and **Folder**. The notice at the top says only a PDF can go to Incoming Docs.

![Incoming Docs with Queue and Folder under Destination](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-freshin.png)

If you were looking for a person’s name, check the destination first. Leave with **Back** when you are only comparing. [Follow a PDF to the receiving Inbox](Demo-document-handoff).

## If they chose Msg

Click **Msg**. In this example the list contains subjects. Open the subject for the practice message.

![Message list with the received PDFs subject](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-ddmsgs02.png)

In the message, look for **Attachments**. A patient name in a list on its own doesn’t tell you which files travelled.

![Received message with its attachment link above the reply controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-ddmsgs03.png)

Open the attachment link. Our example contains two separate PDF rows. Each has its own download control.

![Two files with separate download icons](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-ddmsgs04.png)

We checked the bytes of the two stored PDFs in the practice test. A separate browser request was interrupted in the wider attachment check. [Read the test limits](Validation-record#office-and-recovery-checks).

## If they chose Documents

Reopen the same **Master Record → Documents**. Only search this list after checking the record number. Here we searched for part of the description, **Office tour**.

![A single matching description inside the Master Record’s Documents list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-afterletter.png)

[See the other ways to add an entry](Document-entry-choices). If the expected file is missing, compare these three starting points before making another copy.

[Send one practice PDF and find it in another Inbox](Demo-document-handoff) · [Add Document, Add Link or Add HTML?](Document-entry-choices) · [Find your way around the Inbox](Inbox-controls) · [Attach a chart item to a message](Messenger-attachments)
