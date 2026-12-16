# Recover an interrupted note without losing text

[Home](Home) / [Clinical staff](Clinical-staff) / [Encounter notes](Patient-chart-and-encounters)

If a save fails, **keep the editor open**. Check the patient, author, date and note you intended to change. A new note can contain recovered text. Its presence on screen does not prove the original entry changed.

## Which prompt appeared?

| Situation | What to do |
| --- | --- |
| Another user is editing this note | Coordinate with the editor and try again after they finish. If CARLOS opens a new note, check the date and issues before entering anything. The locked note's issues are not selected for you. |
| You started editing in another window | Find that window first. Continuing transfers editing here. The earlier window will no longer be able to save this note or its draft. |
| You select Edit on a different note with unsaved work | Read the save question. If the first save fails, stay with that editor. If it succeeds but a colleague has taken the second note, verify the first in history before trying the second again. |
| CARLOS says the note is being edited elsewhere when you save | The displaced editor keeps the visible text. Its attempted save was refused. The last draft from before takeover may still exist. Compare the active editor with the saved note before reconciling missing text. |
| The old browser crashed | After the editor stops renewing the lock, the default expiry is five minutes. A clinic can change this interval. An active editor can keep renewing it. |

## A new note reappears after Exit

If you dismiss the **Exit** confirmation, the open editor and text remain. Confirming exit can leave an automatic draft for the same patient and author. Even an abrupt window closure can leave both a draft and a lock. Reopen the same chart as the author, resolve any takeover prompt and compare the recovered text with existing notes. A covering provider will need an explicit handoff. They cannot rely on opening your pending draft.

Use **Save** when ready to keep the recovered note. Reopen and verify it. A successful save clears that draft.

### Did it keep the last few words?

Look at the end of the line in these pictures. We used [Ari’s fictional record](Patient-registration#start-from-an-empty-appointment) and typed a sentence about a blue folder. The **Draft Saved** time appeared under **Assign Issues**. We clicked **Exit**, then dismissed the question about closing the encounter. The whole line was still visible, right through “training desk.”

![Open editor with a sentence ending in training desk and a Draft Saved time beneath the note](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-draft-full-text.png)

In this training run we then confirmed **Exit** and reopened Ari’s chart as the same author. The reopened draft ends at “the t”. The rest of the sentence was visible when we left. It hadn’t made it into that draft.

![Reopened note ending partway through the word training with the remaining words missing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-draft-recovered-prefix.png)

**Check the end of the text as well as the beginning.** If your original editor is still open, keep it available while you compare. In this example we knew the exact words from the exercise. We completed the line and added “Practice copy checked.”

![Complete practice sentence and the new line Practice copy checked in the editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-draft-text-completed.png)

We clicked the floppy disk **Save** and reopened the chart. Look below the last line, on the right. The encounter date and **rev 1** are now visible. Both lines are intact. We can still edit this entry. For the separate signing controls, see [two versions of a signed note](Practice-clinic#3-see-two-versions-of-the-same-note).

![Reopened editor showing both lines, an encounter date and rev 1 after Save](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-draft-saved-reopened.png)

## Reconcile the two windows

1. Establish which window can save. Keep both in a private workspace until the difference is resolved. Avoid email, personal notes, screenshots and public support tickets for clinical text.
2. Compare the patient header, encounter time, last saved version and outstanding text. If another person made changes, agree which editor will complete the entry.
3. Reconcile only the missing information in the authorised editor. Check the selected issues again. If the original has already been signed, use [chart corrections](Chart-corrections).
4. Save once and reopen the intended note. Verify its content, author and status. Close the displaced window after confirming the result. Check for an unintended second note before signing.

If a lock persists after the original editor has closed, give support the time, build, window sequence and exact prompt through the clinic's approved channel. The [operator reference](Server-configuration-reference) describes the timeout. Never resolve a competing edit by sharing an account.

[Sign-in and navigation](Signing-in-and-navigation) · [Tickler Manager](Follow-up-and-team-coverage) · [Downtime](Downtime-and-return-to-service)
