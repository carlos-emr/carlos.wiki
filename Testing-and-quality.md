# Testing and quality

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Write tests and check your changes before submitting them.

**For:** Developers, testers, and contributors.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Pick checks that match the change

A pure Java rule can use a unit test. Database behavior needs an integration test with isolated data. A change to staff workflow needs a browser check that enters through the same UI links a person uses and verifies the saved result, not just a success message. Use synthetic patients and accounts, and cover both allowed and denied access where permissions matter.

The current test suite is under `src/test/` and uses JUnit Jupiter. The [test guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/test/README.md) documents local commands such as `mvn test` and focused test patterns. Browser checks under `scripts/` cover appointments, charting, messaging, labs, prevention, prescribing, forms, and billing. The [clinical browser-check guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/ui-tests/clinical-workflow-browser-checks.md) explains their entry-point and database assertions. Run these commands only in an appropriate development environment.

> **SCREENSHOT NEEDED — DEV-TESTS:** Capture a focused test result and a browser check's fictional patient view for release/2026.08. Show the command, test name, and pass/fail summary without secrets.

Record the tested branch and environment in the pull request. If a check cannot run, explain why and what manual verification remains; do not mark it passed. No CARLOS build or test was run in preparing this wiki.

## Related pages

[Development environment](Development-environment) · [Contributing code](Contributing-code)
