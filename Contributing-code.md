# Contributing code

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Good contributions make a clinic behavior easier to understand, safer, or more reliable. Start with a small issue you can reproduce and describe it from the user’s point of view. That description helps others review the code because they know what should change at the screen.

## Prepare a contribution

Read the project's [contribution guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/CONTRIBUTING.md) and [release process](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/release-process.md) before choosing a branch. A feature normally belongs on the development line; a supported-release fix belongs on the affected maintenance line. Keep the change focused, preserve existing copyright notices, and sign off commits as the project requires.

Explain the problem with a concrete staff or operator action, then describe the resulting behavior. Include tests, any database or configuration changes, and the expected effect on current installations. For interface changes, describe permission and error behavior. For visible changes, update the relevant wiki guide and mark any screenshot that must be recaptured.

A reviewer needs to reproduce the result. Include the exact commands you ran, their outcome, and anything you could not verify. Follow review comments on the same branch and check the final diff before merging. This wiki links to release/2026.08 source; a later code change may need a newer release-specific guide.

Before sending a change for review, check formatting, focused tests, and the affected workflow with fictional data. Explain any release or migration concern plainly. If you discover a documentation gap while working, update the relevant guide so the next contributor does not have to rediscover it.

## Related pages

[Contributing to the wiki](Contributing-to-the-wiki) · [Testing and quality](Testing-and-quality)

[Releases and maintenance](Release-and-maintenance-process)
