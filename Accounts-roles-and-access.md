# Set up, change or close a staff account

[Home](Home) / [Clinic administration](Clinic-administration)

**Setting up a staff member?** [Follow one provider number through all three setup screens](Staff-account-map) · [Print the handover sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Account-handover.pdf)

**Staff change.** [Compare the provider association, schedule, existing tickler and activity report](Demo-staff-change).

A **provider record** identifies a person in CARLOS. A **login record** lets them sign in. **Roles and rights** determine which tasks they can perform. A name on a schedule alone tells you very little about access.

## A new staff member starts on Monday

![Administration Panel with User Management expanded and separate links for provider, login and role](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/administration.png)

*Provider identity, login and roles are managed separately. · Earlier beta 11 example*

1. Ask the manager to confirm the person’s duties, sites, supervisor and start date. List the actions they need, such as booking an appointment, assigning a document or signing a note.
2. Open **Administration → User Management → Search/Edit Provider Records**. Check for an existing person, including inactive staff. Select their provider number to edit and choose **Update Record**. For a genuinely new person, use **Add a Provider Record**. Verify identity, professional identifiers where relevant and site membership.
3. Use **Add a Login Record**. Link the individual login to the intended provider number. Arrange initial sign-in privately through the clinic’s approved channel. Keep passwords and PINs out of training materials and tickets.
4. Open **User Management → Assign Role to Provider** and confirm the provider number. A new record may have no role. Use the clinic’s existing least-privileged role and review **Assign Role/Rights to Object** for its permissions. Changes to shared rights can affect everyone using that role. If a new role is needed, authorized administrators can use **System Management → Add A Role**.
5. Have the person sign in with their own account. In a training environment, verify that they can complete an expected task and cannot open a restricted area. Check the site, schedule, Inbox and print identity separately.

![Add a Provider form with provider number, name, type, contact and professional identifiers](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/provider-add.png)

*Search existing providers first. Use the assigned provider number to link the right person to the login.*

![Update Provider Role showing the last-name filter, provider number, role, primary role and action columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/roles.png)

*Confirm the provider number and intended role before selecting Add or Update. The example roles reflect a training system.*

Delegated administrators have limits on who they can manage. Check active shared sites where site restrictions apply. Refer changes involving unrestricted privileges such as `_admin` or `_all` to an unrestricted administrator. Preserve an authorized route for managing administrators.

### Find the provider number again

Open **User Management → Search/Edit Provider Records**. Here we selected **Last Name**, typed the training surname and left **Active Only** checked.

![Search a Provider with Last Name, Active Only and the training provider surname](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-provider-search.png)

Click **Search**. Check the name and the **Status** column. Click the **ID** at the left to open the record. The little search field above the rows narrows this table.

![Single active provider match with an ID link, separate search field and Active status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-provider-match.png)

## Resolve a lockout

<details>
<summary>Show the account management menu</summary>

![User Management menu with separate entries for provider records, logins, role assignment and unlocking](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/users-menu.png)

*Use the approved identity verification procedure before selecting Unlock Account.*

</details>

Verify the person’s identity first. Check **User Management → Search/Edit/Delete Security Records** for the login’s status and associated provider. For an account lock, use **Unlock Account**, select the correct account and choose **Unlock**. A second-factor retry delay is separate. After five wrong codes allow five minutes from the last failure, then use a fresh code. Each valid code is accepted once.

If the person can sign in but cannot see a menu, inspect role, site and feature availability. A password reset can interrupt active sessions and connected applications. Avoid resetting credentials to troubleshoot a missing menu.

[Follow a staff transfer in pictures](Demo-staff-handover) to see the difference between a role, an expiry date and an outstanding task.

## Leave, transfer or departure

- [Tickler Manager](Follow-up-and-team-coverage) filters by assignee. The [Inbox](Inbox-routing-and-coverage) has its own forwarding and routing controls.
- At the approved time, disable access through the security record. Review provider status, group and site membership, schedules and connected applications separately. Preserve chart attribution and audit history.
- Verify the saved status and access revocation. Check connected SOAP and OAuth clients with their owners. Revisit outstanding lists after the change since new reports may still identify the departing provider.

[Audit access](Privacy-and-audit) · [Delegated administration](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/delegated-administration-boundaries.md) · [Revocation behaviour](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/account-access-revocation.md)
