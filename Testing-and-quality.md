# Testing and quality

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

A useful test checks a behavior someone relies on, not merely that a method runs. Start with the clinic task affected by the change, then choose the smallest automated check that would catch the failure. Some changes also need a browser check because the saved state or visible status is what matters.

[Try a focused browser check](Developer-playwright-walkthrough) · [Compare two provider settings](Developer-document-folders)

## Pick checks that match the change

A pure Java rule can use a unit test. Database behavior needs an integration test with isolated data. A change to staff workflow needs a browser check that enters through the same UI links a person uses and verifies the saved result, not just a success message. Use synthetic patients and accounts, and cover both allowed and denied access where permissions matter.

The current test suite is under `src/test/` and uses JUnit Jupiter. The [test guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/test/README.md) documents local commands such as `mvn test` and focused test patterns. Browser checks under `scripts/` cover appointments, charting, messaging, labs, prevention, prescribing, forms, and billing. The [clinical browser-check guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/clinical-workflow-browser-checks.md) explains their entry-point and database assertions. Run these commands only in an appropriate development environment.

Record the tested branch and environment in the pull request. If a check cannot run, explain why and what manual verification remains; do not mark it passed.

## Reproduce a documentation check

From a checkout at the [reviewed revision](Validation-record) with the development prerequisites installed, select tests by the behaviour you are describing. For example, the first command exercises note locking and the class allergy checks. The second lists selected browser workflows without connecting to a clinic.

```bash
mvn -B -ntp -Dtest=NoteLockLeaseUnitTest,RxShortcutIngredientAllergyUnitTest test
node scripts/run-playwright-suite.js --province ON --only appointment-lifecycle --only tickler-crud --list
```

For a live run follow the [Debian installation validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md) on a disposable host. The setup configures a particular province, sample data, user settings and the packaged browser. Tests can create, change and remove records. Keep an existing installation out of this workflow.

Review the selected names, actual run count, skips, failures and cleanup. Inspect the resulting appointment and task in the UI as well as the saved record. A direct page visit confirms layout only. A release decision requires the project’s full qualification process.

## Related pages

[Build and validate Debian packages](Package-build-and-validation) · [Development environment](Development-environment) · [Contributing code](Contributing-code)
