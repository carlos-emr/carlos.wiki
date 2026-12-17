# Attach a chart item to a message

[Messenger](Messenger-and-patient-links) / [Documents](Documents-and-faxes)

**Looking for a file in another person’s Inbox?** [Check which button sent it](Document-destination). The practice attachment checks included a successful PDF comparison, although the wider browser run [ended with an interrupted request](Validation-record#office-and-recovery-checks).

A name in the **Patient** column tells you the message is linked to that chart. To open a file sent with the message, look for a paperclip beside the subject and **Attachments** inside the message.

## See what’s going into the message

1. Open the training eChart. Click **+** beside **Messenger**. The selected patient appears below the message editor.
2. Click **Attach Demographic** below the editor. The new window lists sections of the record. Click **Preview** beside a section to check the PDF it would produce.
3. Tick the items to include and click **Attach Document**. Wait for **Message has attachments!** below the editor. CARLOS can generate a PDF from the selected items. The recipient list still belongs to the message editor.
4. For a local training example, choose your own training account and use **Send Message**. Open **Msg** and click the subject. Open **Click here to view attachment**. Our two selections produced two download buttons.

![Selected demographic and the attachment button below the editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-selected-demographic-and-the-attachment-button-below-the.png)

![Two chart items selected with Attach Document below the choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-two-chart-items-selected-with-attach-document-below.png)

The composer also displays a warning about which recipients can receive the attachments. Check the account and look for the actual files in the received message. In the example, the same doctor account sent and received the message in an isolated clinic.

![Message has attachments below the editor with the selected patient and the training account as recipient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-message-has-attachments-below-the-editor-with-the.png)

![Two messages linked to Jo with a paperclip beside only one subject](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-two-messages-linked-to-jo-with-a-paperclip.png)

*Both messages name Jo in the patient column. Look beside the subject for the paperclip.*

## Why did I get another window?

An attached PDF opens as a file. Some messages carry transferred chart items and open a list with **Save Attachments**. This window deals with the selected items. **Reply** opens another message, and **Write to eChart** is a separate action on the linked message.

![Attachments link in the received message](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-attachments-link-in-the-received-message.png)

![Two separate download buttons for the two selected chart items](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-two-separate-download-buttons-for-the-two-selected.png)

![Expanded list of transferred items with Save Attachments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-expanded-list-of-transferred-items-with-save-attachments.png)

*This is the other window you may see when you follow an attachment link.*

## Where did the original go after my reply?

**Send and Archive** on a reply sends the reply and moves the original into your archive. **Sent Messages** is where to look for your reply. The linked patient record still has its own [Messenger list](Messenger-and-patient-links).

![Reply window with Send and Archive beside Send Message](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-reply-window-with-send-and-archive-beside-send.png)

[Recipient groups](Messenger-groups) · [Tickler attachments](Follow-up-and-team-coverage)

**Testing this route?** The practice attachment opened with the expected bytes. A separate script request was interrupted on the return trip. [See what the browser check covered](Validation-record#browser-checks-that-need-context) before treating that message as a failed attachment.
