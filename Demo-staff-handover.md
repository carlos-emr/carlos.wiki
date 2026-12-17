# A staff member changes desks. What happens to their access?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**[Sign in](Your-first-day#sign-in) to a [practice clinic](Practice-setup).** An authorized administrator needs a disposable staff profile and permission to change its assignments. These pictures use fictional records on the Ontario beta 11 candidate.

There are three different questions here. Which roles are assigned? Can the person sign in? Who still owns the work? Start with the provider number. A familiar surname can belong to several people.

## Read the rows for one provider

Open **Administration → User Management → Assign Role to Provider**. Filter by the practice surname. Find the provider number and check **Role** and **Primary EMR Role** separately. Our fictional staff member started with one assigned role, **doctor**.

![Doctor selected on one row with a warning that the provider needs a primary role](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamoriginal.png)

Read the warning at the top. This profile has a role, but the **Primary EMR Role** column is blank. We selected **receptionist** on the existing row. The drop-down changed and **Add** became available. So far nothing has been saved.

![Receptionist selected in the same row, with Add and Update beside it](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamselected.png)

After **Add**, we repeated the filter. Provider **896982** now has two rows. **doctor** is still there and **receptionist** shows **Yes** under **Primary EMR Role**. If you were expecting a replacement, stop here and check what the account should retain.

![Two rows for provider 896982 with Yes next to receptionist](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamreopen.png)

We removed only the temporary assignment using **Delete** on its role row in the training copy. Another search found just **doctor**. This time **Yes** appeared on that row. Compare the primary role as well as the number of rows. The provider and login still have their own records.

![Doctor is the only role left and now shows Yes in the primary column](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamfinal.png)

For someone who is continuing to work, have them start a fresh session with their own account. Check an expected menu and the provider and site in use. [A missing schedule](Tip-empty-day) can have a different cause.

## Verify the login separately

Open **User Management → Search/Edit/Delete Security Records**. Search for the user and check the associated provider number. Our administrator used a disposable login to try a past expiry date. Leave a working account’s expiry alone during practice.

The administrator checked **Expiry Date**, selected the date from the calendar and chose **Update Record**. The next page confirmed a security record update.

![Security Record Updated Successfully with the practice record number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamupdated.png)

Search again, open the same login and read **both** the checkbox and the date. This small part of the reopened page is all we needed to share. A date in an unchecked field is easy to misread.

![Checked Expiry Date and the saved past date on reopening the training login](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-teamexpiry.png)

This check confirmed the saved setting. For an actual departure, have the account administrator verify access has ended using the [account closure procedure](Accounts-roles-and-access#leave-transfer-or-departure). A success message by itself can’t establish that.

## Who still has the task?

For this check we used another fictional profile with an inactive **provider**. Open **Tickler** from the schedule, find an outstanding reminder and open **Edit Tickler**. **Assigned To** still shows the old name with **(Inactive)**. That label concerns the provider. It doesn’t tell you the expiry date on a login.

![Edit Tickler with the inactive assignee still selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-inactive07.png)

We changed only **Priority** and saved. The active task still showed the same name in the list. **Active** describes the task.

![Tickler Manager showing High priority and the original assignee](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-inactive10.png)

For an approved transfer, verify the intended person in **Assigned To** after reopening and check the receiving list using the same status and date range. Compare [future bookings and provider associations](Demo-staff-change) separately.

**Only the person’s phone changed?** Keep the role and provider records intact. Use [the replaced-device instructions](Verification-code#my-authenticator-was-on-my-old-phone).

[Return to the schedule](Tip-back-to-schedule) · [Log out](Your-first-day#log-out) · [Choose another demo](Guided-demos)
