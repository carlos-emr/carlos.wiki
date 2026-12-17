# Match four browser checks to the reader’s screen

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

The [candidate record](Validation-record#sign-in-and-walkthrough-review) covers four targeted reruns with the project scripts. These are stateful tests. Run them only in a prepared, isolated package test environment using generated data. Start in the source tree with the [validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md) environment already set.

## List the selection

```bash
node scripts/run-playwright-suite.js --province ON --only appointment-search-history --only note-browser-controls --list
node scripts/run-playwright-suite.js --province BC --only billing-bc-bill-status-filters --only billing-bc-account-reports --list
```

![The two Ontario-compatible checks in the suite list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devonlist.png)

![The two BC checks in the suite list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devbclist.png)

Listing names doesn’t run them. Use the matching host below. Check each exit status and final PASS line. Our screenshots show the count of passing step lines from the saved logs.

## Ontario practice instance

```bash
node scripts/appointment-search-history-playwright-checks.js
node scripts/note-browser-controls-playwright-checks.js
```

**Appointment search.** Start from [the provider’s S button](Find-an-open-appointment). Compare the same provider and search range. The test creates its own appointments and checks both the offered slots and history.

![The appointment search before submitting the initial range](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qappt05.png)

![First available time 09:00 on December 17 before the fixture booking](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-find-an-open-appointment-qappt08.png)

![The rerun starts at 09:15 after 09:00 was occupied](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-find-an-open-appointment-qappt09.png)

![Two fixture appointments on different dates with separate history links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qappt10.png)

The final assertion follows each date to its editor. Compare identities as well as the number of rows. [Read the test](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/appointment-search-history-playwright-checks.js).

![Final PASS and seven successful steps](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devappointment-search-history.png)

**Note browser.** [The guide](Demo-note-lists) follows two lists. The script uses three document fixtures with different content, update and observation dates, then checks the printed note. Verify the ordering and the selected text independently.

![Three documents sorted by Content on the generated chart](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qnote10.png)

![Update shown above the first date column after changing sort](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qnote11.png)

![The others view retains two rows and the selected sort](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qnote12.png)

![A status filter narrows the document list to B](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qnote15.png)

![The other status leaves document A](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qnote18.png)

[Read the test](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/note-browser-controls-playwright-checks.js).

![Final PASS and eight successful steps including printing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devnote-browser-controls.png)

## BC practice instance

```bash
node scripts/billing-bc-bill-status-filters-playwright-checks.js
node scripts/billing-bc-account-reports-playwright-checks.js
```

**Invoice filters.** [The guide](Demo-bc-filters) shows the status and type controls. Compare the specific invoices returned with Private cleared, then selected. The new run uses different identifiers. [Read the assertions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/billing-bc-bill-status-filters-playwright-checks.js).

![Two generated MSP results without the private invoice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qbc21.png)

![Three results with all billing types](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qbc25.png)

![Final PASS and eight successful steps for BC Bill Status](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devbilling-bc-bill-status-filters.png)

**Accounting reports.** [The report chooser](BC-report-chooser) shows the selections. [The test](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/billing-bc-account-reports-playwright-checks.js) checks Write-Off and Payments and Refunds output, including provider and payee details, plus the summary download.

![Accounting Reports opened from BC Administration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qbar03.png)

![Provider, payee and date controls as the first report is requested](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qbar07.png)

![Spreadsheet choice for the final summary](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-qbar13.png)

![Final PASS and five successful steps for Accounting Reports](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-screen-tests-devbilling-bc-account-reports.png)

A passing filter test says nothing about how the [multi-line return link](Demo-bc-remittance) chooses its row. Keep that discrepancy on the release checklist.

[Testing and quality](Testing-and-quality) · [Reproduce a guide with Playwright](Developer-playwright-walkthrough)

[Repeat a focused Node test](Developer-booking-test) · [Check a translated button](Developer-label-check)
