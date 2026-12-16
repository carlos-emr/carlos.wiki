# Find a missing sender and review failed emails

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

Start with **Administration → Emails**. There are two links. Choose **Configure Email** for the account instructions or **Manage Emails** to investigate a message already submitted.

![Administration panel with the Emails section closed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-ec01.png)

![Configure Email and Manage Emails in the open section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-ec02.png)

## The sender is missing

**Configure Email** opens an administrator guide. It describes SMTP and API accounts and refers to the server's `emailConfig` table. The page has no account editor. Ask the person who maintains CARLOS to check whether the clinic's sending account is active and available to this user. Give them the expected sender name and the time of the check.

Open a new draft and compare **From** with the account you expected. In the test CARLOS offered the configured training sender.

![Sender selector above the subject line](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-email-from-an-eform-ec14.png)

## The sender is there but the message is missing

In **Manage Emails**, check both dates. Select **All** for status first, then choose **Fetch Emails**. Narrow by **Sender**, **Patient Name** or status. The strips below show the actions on individual training results.

![Start date picker in Search Emails](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-ec17.png)

![Search by sender, name and status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-ec26.png)

![SUCCESS with the timestamp and Copy action](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-demo-email-viewmailboth.png)

**FAILED** means CARLOS recorded a failure. **Resolve** asks for confirmation and changes the entry to **RESOLVED**. After reloading the page in the test, the resolved row no longer offered Resolve. The original attempt was still in the log.

![Failed email with Resolve and Copy actions](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-viewmailfail.png)

![Same attempt after confirmation and a fresh search for resolved rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-viewmaildone.png)

**Copy and Open as New Email to Patient** starts a new draft. Check the address and files in that window. For **UNCONFIRMED**, CARLOS tells you to check the sending provider before creating another email. That result has neither button.

![An unconfirmed training entry with guidance in place of the two actions](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-outgoing-email-mailunknown.png)

[What to check in the CARLOS email window](Email-from-an-eForm) · [Follow a test email from the form to the delivery log](Demo-email) · [Does SUCCESS mean the person read my email?](Tip-sent)
