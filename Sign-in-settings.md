# What will this person see at the next login?

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

Start with the [staff account map](Staff-account-map). A provider can have a schedule before a working login exists. On a practice system, use a separate fictional staff login for this exercise. Changing this setting affects that person’s next sign-in.

## Check the account

From **Administration → User Management**, open **Search/Edit/Delete Security Records**. Find the intended sign-in name and compare the linked provider. If you can’t see this area, ask the person who manages staff accounts.

![User Management on the Ontario training installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-sign-in-settings-ontstaff.png)

Look for **Enable MFA** in the account editor. Here it is before we changed the practice account.

![Enable MFA unchecked](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-sign-in-settings-mfbefore.png)

When we selected it, a message appeared about the next login.

![Enable MFA checked on the practice login](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-sign-in-settings-mfcheck.png)

![The first-login registration notice beside the setting](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-sign-in-settings-mfnote.png)

Use **Update Record** to save an approved change. Reopen the same record and check the selection. Leave private account fields out of pictures.

## Ask the account holder to check

1. Have them use their own clinic address and account in a separate browser profile.
2. On this training copy the first sign-in showed [Sync Authenticator App](Verification-code#does-it-say-sync-authenticator-app). Let the account holder complete it privately.
3. Have them log out and sign in again. The second visit asked for a verification code. It didn’t ask them to register a second time.

For a new device, confirm the request through the clinic’s usual account support process. Changing a provider’s name or opening another schedule won’t restore access. The test here covered enrolment and a later sign-in. It did not test the change of device.

[See the clinic-wide agreement](Account-agreement) · [Check which settings are personal](Personal-or-clinic)

[A provider, a sign-in and a role for the same person](Staff-account-map) · [Set up, change or close a staff account](Accounts-roles-and-access) · [Why am I being asked for another code?](Verification-code)
