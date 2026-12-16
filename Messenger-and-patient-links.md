# Where does a message show the patient?

[Home](Home) / [Messages and ticklers](Messages-and-ticklers)

Look at the **Patient** column in **Msg**. In this example the subject says “Practice message for Jo”, but it’s the name at the far right that tells you CARLOS has a link to Jo’s record.

![Messenger Inbox with a new message and Jo Example-Robin in the Patient column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/msg-received.png)

*Click the subject to open the message.*

## Start in the chart

Click **+** beside **Messenger** in the eChart. You’ll get the message editor with that patient selected. Pick a recipient under **Local Members**, fill in **Subject** and the message, then scroll below the editor to check **Selected Demographic**. That’s the chart attached to the message. The people ticked on the left get the message.

![Create a Message opened from Jo’s eChart with a local member selected and the subject filled in](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/msg-linked.png)

*The recipient list and the editor sit side by side. The patient selector is further down.*

![Selected Demographic showing Jo underneath Link this message to, with Search Demographic, Attach Demographic and Clear Selected Demographic](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/demo-selection.png)

*In this example CARLOS filled in Jo’s name because we started in the chart.*

You can also start from **Msg → Compose Message** on the schedule. In that case, use **Search Demographic**, check the match, then **Attach Demographic**. **Clear Selected Demographic** clears that choice. **Send Message** sends the message to the selected recipients.

## Open a linked message

![View Message showing the Linked row, M, E, Rx and Write to eChart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/msg-read.png)

*Look below Reply and Forward for the patient’s name and chart shortcuts.*

- **M** opens the Master Record, **E** the eChart and **Rx** the prescription screen.
- **Write to eChart** is a separate action. Simply linking a conversation gives you shortcuts to the chart.
- To find a record from an open message, use **Link To → Search Demo**. Here, “Demo” is short for demographic. Check the name under **Selected Demo**, then choose **Link to Demo**. **Clear** clears the selection. Look under **Linked** to see the actual association.

## Find the conversation from the eChart

Click the word **Messenger** beside the **+** in the chart. The heading now says **Messages related to** followed by the patient’s name. Click a subject to reopen it.

![Messenger list opened from Jo’s chart with Practice message for Jo in the subject column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/in-chart-full.png)

*The chart brings up messages for this patient. The schedule’s Msg link opens your Inbox.*

## Reply without retyping the subject

**Reply** opens a new editor with the sender selected, **Re:** in the subject and the original text quoted below. **Reply All** and **Forward** are beside it. You can see the recipient list before you send.

![Reply editor showing the selected member, Re subject and a quoted copy of the original message](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/msg-reply.png)

*This exchange stayed inside the training clinic. The demo account sent a message to itself.*

Looking for a message you’ve already sent? Use **Back To Inbox → Sent Messages**. For a dated reminder, open [Tickler Manager](Follow-up-and-team-coverage).

## More illustrated guides

- [Attach a chart item to a message](Messenger-attachments)
- [Put a group of names in Messenger](Messenger-groups)

## Carry text into a chart

- [Put a linked message into the chart editor](Message-to-chart)
