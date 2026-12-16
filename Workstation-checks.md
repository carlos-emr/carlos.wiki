# Check the clinic screens after an install or upgrade

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

**Starting here?** After the operator clears this copy for use, [sign in with your own account](Your-first-day#sign-in), then check the account, date and provider before the first search. [Try the route in pictures](Demo-first-session).

Use this page alongside the [server checks](Upgrades-and-migration#verify-before-reopening). It makes a short comparison you can repeat on an isolated rehearsal copy. The pictures show the **beta11 endpoint** of a training installation. They don't show a transfer of this fictional chart from an earlier release.

**New demonstration installation** — Choose a fictional chart and add a [practice form and PDF](Demo-desk-slips) if needed. An empty production installation won't contain these examples. Keep a [migration target](Migrating-from-OSCAR19) unused until its import instructions call for sign-in.

**Upgrade rehearsal** — Before the change, record the application version, role, clinic, chart number, one booking's time and status, a saved form subject and a document you can open. Keep the comparison sheet in the approved workspace. Repeat the same checks with the same role after the upgrade. Block outgoing deliveries on the rehearsal copy.

Use the **same account, site, dates and filters** in both columns of the [comparison sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Upgrade-comparison.pdf). If staff use more than one site or role, keep a separate comparison for each affected view.

### Start at the address you will actually use

Open the address supplied by the operator. Confirm that the site and certificate are expected, then follow [the sign-in steps](Your-first-day#sign-in). Check your account, site, date and provider. On an empty first installation you can [test navigation without adding any records](Demo-first-session).

![The schedule on the newly installed training system](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-workstation-checks-emptyprovider.png)

If an upgrade moved you to a new host, [compare the source and receiver](Receiver-checks) before interpreting an empty result.

## 1. Follow a known search result

In **Search**, use a distinctive last name. Compare the numeric record identifier in the results with the Master Record. We used Jo Example-Robin, chart record **3017**. Your numbers will differ.

![Last name in the Name search box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-aftername.png)

![One result with the record number and chart shortcuts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterrow.png)

![The same fictional record open in the Master Record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterrec.png)

## 2. Check a date and a status

Open **Appointment History**. Read the date, start time, provider and status on one line. Jo's December 22 booking starts at **10:30** and says **Cancelled**. A cancelled booking is particularly useful because the day sheet and the history can look different.

![Cancelled booking and its original time in the history](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterappt.png)

## 3. Open the chart and check both copies

Return to the eChart. Compare the person's name and an existing note or summary item. Open **eForms**, then **Current eForms** and look for the known subject. Here it's **Training receipt E-21**.

![Reopened training chart with notes and side lists](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterchart.png)

![Available templates for the same person](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterforms.png)

![Current eForms including the receipt and its two source slips](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-aftersaved.png)

Open **Documents** and locate the corresponding entry. Open the file itself. Compare a known detail inside the PDF as well as the row's date. This checks that the installation can retrieve the file behind the database entry.

![Document Manager with the filed E-21 receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterdoc.png)

## 4. Check an existing report

With reporting access, open a known template and compare one result with your recorded baseline. On our training system [Desk 01](Bookings-by-date) includes the cancelled booking with status **C**.

![The installed December bookings template](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-workstation-checks-afterstudy.png)

![Booking date, start time, provider and status in the report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-bookings-by-date-rep01out.png)

## If something differs

Record the screen, field, expected value and observed value. Check filters, site and time zone first. For a missing file, mismatched chart or unexplained difference, keep the system closed to routine use and follow [upgrade recovery](Upgrade-recovery). A successful browser check covers this example only. Finish the server, backup, integration and local sign-off checks in the runbook.

[Install CARLOS on Ubuntu 26.04](Installation-and-deployment) · [Upgrade CARLOS on Ubuntu](Upgrades-and-migration) · [When an upgrade stops or checks fail](Upgrade-recovery)
