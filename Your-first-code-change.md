# Make your first code change

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Try a small code change, test it, and prepare it for review.

**For:** Developers new to the CARLOS codebase.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Make a small, reviewable change

Start with a reported clinic task or a small defect, and read the related guide in [Using CARLOS](Using-CARLOS). Choose a branch according to the [release process](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/release-process.md); fixes for a supported release begin from its maintenance branch. Find the page or Java handler that owns the behavior, then trace the data and permission checks before editing.

Make the smallest change that fixes the problem. Add a test that fails for the old behavior and passes for the new one, using fictional data. Run the relevant test and build commands in your own development environment, and check the workflow in the browser when it changes what staff see. Review the diff for patient data, accidental files, and unrelated edits.

> **SCREENSHOT NEEDED — DEV-FIRST-CHANGE:** Capture a compact editor diff, the related test, and a fictional before/after application screen. Each frame should show the same behavior, with no real data.

Write a pull request that states the clinical trigger, changed behavior, test result, and any release or migration effect. Follow the project's [contribution guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/CONTRIBUTING.md) for sign-off and review. This wiki's source review did not execute the build or tests.

## Related pages

[Development environment](Development-environment) · [Architecture and codebase](Architecture-and-codebase) · [Contributing code](Contributing-code)
