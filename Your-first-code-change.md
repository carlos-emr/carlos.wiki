# Make your first code change

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Choose a small behavior that you can explain to someone who uses CARLOS. Find the screen, follow the request into the code, and write down what should happen before you edit it. A narrow change gives you a clean way to check permissions, validation, tests, and the visible result.

## Make a small, reviewable change

Start with a reported clinic task or a small defect, and read the related guide in [Using CARLOS](Using-CARLOS). Choose a branch according to the [release process](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/release-process.md); fixes for a supported release begin from its maintenance branch. Find the page or Java handler that owns the behavior, then trace the data and permission checks before editing.

Make the smallest change that fixes the problem. Add a test that fails for the old behavior and passes for the new one, using fictional data. Run the relevant test and build commands in your own development environment, and check the workflow in the browser when it changes what staff see. Review the diff for patient data, accidental files, and unrelated edits.

Write a pull request that states the action that starts the behaviour, changed behavior, test result, and any release or migration effect. Follow the project's [contribution guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/CONTRIBUTING.md) for sign-off and review.

## Try a local example

[Add a seven-line booking test](Developer-booking-test). Compare the original and changed test counts, then review the one-file diff. [Trace the same area of CARLOS to a practice record](Developer-record-map).

## Related pages

[Development environment](Development-environment) · [Architecture and codebase](Architecture-and-codebase) · [Contributing code](Contributing-code)
