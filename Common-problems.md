# Help with common problems

[Home](Home) / [Using CARLOS](Using-CARLOS)

When something looks wrong, start with what you can see and what you were trying to do. A missing appointment and a missing menu may have very different causes. The checks here help you rule out the common ones before you ask for help, while keeping the patient record safe.

## You cannot sign in or a link is missing

Check that you are using your clinic's CARLOS address and your own account. Confirm that the keyboard is entering the expected characters and try once more. If the account is locked, the password is forgotten, or a menu item is absent, contact your clinic administrator; repeated guesses can make access harder to restore. A missing option may be a role setting rather than a software fault.

### Which screen are you on?

- [Sign in is asking for my PIN](Tip-sign-in-details)
- [Change your password is asking for three entries](Tip-password-prompt)
- [The login form came back during an edit](Tip-sign-in-returned)
- [The account works but the schedule looks empty](Tip-empty-day)
- [The link is missing on the schedule](Tip-missing-menu)

## You cannot find a patient or appointment

Check spelling, previous names, date, provider, and schedule location. Compare the identifiers shown before changing a patient record. An empty search does not show whether an inactive or duplicate record exists; an authorized person may need to inspect those views before a new record is created.

If the patient appears in **Search** but the appointment is missing, start in **M → Appointment History**. In this example the **10:30** time still appears with a **Cancelled** status. [Compare the two settings of the eye button](Tip-missing-appointment#try-the-eye-button).

![Jo’s 10:30 entry after cancellation with Cancelled in Status and Comments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-appointment-cancelled.png)

## A result, document, or message seems missing

Check the patient chart, Inbox or work list, date range, assignee, and read or archived state. An item’s read state and a related task’s completion state are separate; inspect both views when they are relevant. If an external item is expected but absent, the [integration guide](Integrations-and-services) shows what technical staff can check about the connection.

Look at the top of the window. If it says **Inbox** and you see **Compose Message**, you’re in **Msg**. Open **Inbox** on the schedule for incoming documents and reports.

![Messenger Inbox with Compose Message, Sent Messages and two messages linked to Jo](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-first-day-messenger.png)

![Schedule Inbox with Preview Mode, Incoming Docs and Pending Docs](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-first-day-inbox.png)

## Printing or saving did not behave as expected

**Draft Saved** with a time under the editor? Check the last sentence when you reopen the chart. In [this example](Note-locks-and-recovery#did-it-keep-the-last-few-words) a few words were missing from the recovered draft.

![Open editor with a sentence ending in training desk and a Draft Saved time beneath the note](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-draft-full-text.png)

Reopen the item to see whether it saved. The PDF preview shows the pages and patient details that will be printed or sent. A fax submission has its own queue state; an account with fax-status permission can check **Manage Faxes** before a retry creates a duplicate. For a repeated error, record the exact message and time and [contact support](Help-and-support) without sharing patient information in a public issue.

If the application is unavailable, [When CARLOS is unavailable](Downtime-and-return-to-service) explains the screens to check when it returns.

If the problem continues, tell your clinic support person the time, the screen, and the message you saw. Use your clinic’s approved channel for any patient details. A clear description of the task that failed is usually enough to begin troubleshooting.

## More illustrated guides

- [Quick answers for the clinic](Quick-tips)
- [I know the patient is in CARLOS. Why can’t I find them?](Tip-patient-search)
- [Where did my appointment go?](Tip-missing-appointment)
- [Why doesn’t the Inbox count match my list?](Tip-inbox-count)
- [Where did my saved eForm go?](Tip-saved-eform)

## Related pages

[Help and support](Help-and-support) · [Signing in and finding your way](Signing-in-and-navigation) · [When CARLOS is unavailable](Downtime-and-return-to-service)

## When a list looks different

- [Why does my colleague have a different button?](Tip-different-controls)
- [Why is a booking visible only under all clinics?](Tip-which-site)
- [Why can I see an older eForm in only one window?](Tip-older-form)
- [Why is a value in history missing from my flowsheet?](Tip-missing-measurement)
- [Why do I get three rows for one person?](Tip-report-counts)
