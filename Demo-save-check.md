# Did CARLOS keep the last change?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · A sample booking, a disposable note and a separate training browser.

**[Sign in](Your-first-day#sign-in) to the [practice clinic](Practice-setup).** Open the practice day sheet. Read the interruption example before trying any edits.

An edit box still has your words in it. Has anything been saved yet? Here are two different answers from the Ontario beta 11 practice clinic.

**For desk and chart users.** These were controlled interruptions on fictional records. If a real editor is still open with text you need, keep that window available. Use your clinic’s approved recovery process. You can follow the pictures without closing anything.

## A booking closed before Update Appt

On **Schedule**, we opened the 09:00 appointment and noted the original **Reason** and **Status**. The original reason ends in `noShow`. That word is part of a test label. The actual status is **To Do**.

![Original Reason and To Do status on the 09:00 appointment](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-bkedit.png)

We replaced the reason with **Desk example – new text**. We then closed this disposable browser window before clicking **Update Appt**.

![New words typed in Reason while the original booking is still open](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-bkbefore.png)

Under **M → Appointment History**, the same date and time still show the original reason. The extra words never reached the stored row.

![Original reason still on the 09:00 history row after closing the unfinished edit](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkhiststart.png)

Open that row on the day sheet again. The original reason is back. If the connection disappeared *after* you clicked a button, this example cannot predict the outcome. Check History and the reopened booking before trying again. [See how saved changes appear](Demo-booking-history).

![The original reason back in the reopened booking](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkn.png)

## An eChart note with a draft

The note editor has its own draft mechanism. For this part we used a separate training chart, **E**, and a provider account with note access. The check waited for the first draft to reach CARLOS.

![Text being typed into the central eChart editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra01.png)

![The first piece of text still in the note editor once a draft exists](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra05.png)

We chose **Exit**, dismissed the confirmation and checked the window. The text was still there. After confirming Exit and opening the chart again with the same account, CARLOS put the draft back into the editor. A second account did not receive this author’s draft.

![Original author’s editor after opening the same chart again](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra14.png)

We added another line and let that draft reach the server. This time the test ended the browser session abruptly, with no Exit dialogue.

![A longer draft in the editor before the test window closed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra16.png)

## Check the end of the text

In a fresh session the original author returned to the same chart. There was still a lock from the closed window. The test knew the earlier session had ended. With a real lock, [identify the other editor first](Note-locks-and-recovery).

![Restored longer text after returning to eChart in a new session](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra17.png)

Read the last few words. A draft can end earlier than you remember if the latest keystrokes never reached CARLOS. Here the last line was present. **Save** produced revision **1**. The test counted one unsigned note and no remaining draft for that author and chart.

![The saved editor with rev 1 visible above the note controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-save-check-dra18.png)

**Where do I check later?** Open [Browse Notes](Browse-notes), find the entry by date and author and compare the end of the saved text. An editable draft, a saved revision and a signature are three separate things. [See a second example where the last words were missing](Note-locks-and-recovery).

[Did CARLOS save that before the connection dropped?](Downtime-and-return-to-service) · [Recover an interrupted note without losing text](Note-locks-and-recovery) · [Find and print one encounter note](Browse-notes)

## Check the result and finish

Reopen the booking and the chart separately. Check the saved ending. Avoid repeating the interruption with real work.

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)
