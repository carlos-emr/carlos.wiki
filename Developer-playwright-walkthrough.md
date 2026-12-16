# Reproduce a guide with Playwright

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

**Example change.** An edit to the schedule might change which appointments count toward a provider’s total. [The desk guide](Demo-booking-history) gives you a visible test. The browser script adds database checks.

## Locate the executable check

Use a disposable, network-isolated clinic with generated records. Follow the [Debian validation setup](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md) for the selected revision. It prepares the province, browser, test account, database environment and fixtures. Never aim the suite at a clinic installation.

From the project root, preview the three relevant checks without running them.

```bash
node scripts/run-playwright-suite.js --province ON \
  --only appointment-cancel-no-show \
  --only echart-note-draft-recovery \
  --only inbox-acknowledge-per-provider --list
```

The candidate listed all three under **core**. To see which file a package command starts, look in [package.json](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/package.json).

![Package script name and the JavaScript file it launches](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-playwright-walkthrough-devpaths.png)

## Run one exercise

Inside the prepared disposable validation environment, with its test variables already loaded, run the script directly.

```bash
node scripts/appointment-cancel-no-show-playwright-checks.js
```

Read [the fixture and assertions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/appointment-cancel-no-show-playwright-checks.js) alongside the result. The values below are the observations to reproduce. The generated account names, record numbers and dates will change.

![The controlled starting schedule with four appointments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bkstart.png)

![The same column after two actions with the count down to two](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-booking-history-bksheetc.png)

The test reads the heading, checks the stored N and C status codes and confirms the previous statuses went into the appointment archive. It also checks what happens when a billed confirmation is dismissed. Look for the test result **and** any cleanup failure. A screenshot taken before an assertion is insufficient evidence of a pass.

## Pick the smallest next test

| Question | Check |
| --- | --- |
| Does the original author recover a draft after the window disappears? | [Draft recovery](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/echart-note-draft-recovery-playwright-checks.js) |
| Can B still see the same report after A acknowledges it? | [Two provider Inboxes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/inbox-acknowledge-per-provider-playwright-checks.js) |
| Does an unchanged eForm ask about saving after Print? | [Print decision tests](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/eform-print-save-decision.test.js) and the [toolbar check](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/eform-print-save-playwright-checks.js) |

The print decision tests can run separately.

```bash
node --test scripts/eform-print-save-decision.test.js
```

![Node test summary with nineteen passed and zero failed or skipped](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-playwright-walkthrough-devunit.png)

The browser test for the same behaviour uses a counter for printing and intercepts save requests. Our automatic template selection opened a blank page. With the training receipt selected explicitly the toolbar checks passed. To reproduce the second case, set the two IDs from your own disposable installation.

```bash
EFORM_PRINT_SAVE_DEMOGRAPHIC_NO="${DEMO_ID:?set DEMO_ID}" \
EFORM_PRINT_SAVE_FID="${TEMPLATE_ID:?set TEMPLATE_ID}" \
node scripts/eform-print-save-playwright-checks.js
```

**Where the test ends.** To check an actual PDF, compare the [saved form and filed document](Demo-receipt-check) and see the [renderer documentation](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/eform-browser-pdf-renderer.md). Record the revision, setup, template, test command, result and any remaining gap.

[Testing and quality](Testing-and-quality) · [Development environment](Development-environment) · [Build and check the Debian package set](Package-build-and-validation)
