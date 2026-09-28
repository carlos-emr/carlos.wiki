# Documentation review queue

[Home](Home) / [Contents](Contents)

The 2026.08 guides now cover daily clinic work, application administration, operating a server, and developing CARLOS. The remaining work is to verify them on a running installation and add the images identified by [SCREENSHOT NEEDED markers](Screenshot-capture-queue).

## Live review, in order

1. **Clinic screens:** Follow [a patient visit](Patient-visit-walkthrough) from the schedule into the chart and related lists. Check every visible control and saved state against the guide. Then check the focused guides for results, prescriptions, forms, referrals, billing, and record requests.
2. **Clinic settings:** Use a fictional clinic to check accounts, schedules, forms, reports, audit views, and Inbox or tickler access for a covering account. Confirm which options vary by role or province.
3. **Server operations:** On a suitable 2026.08 installation, check the operator commands, installer prompts, backup status, restore rehearsal, and troubleshooting examples. Record the exact package version and configuration.
4. **Development:** Check file paths, build and test guidance, API examples, and the release process against the exact branch and current project references.
5. **Images:** Work through the [capture queue](Screenshot-capture-queue). Add each image next to its marker only after the text matches the captured screen. Review alt text, fictional data, dark and light rendering, and narrow screens.

A live review can find a difference between the source and the interface, or between one clinic's settings and another's. Correct the guide, note the condition, and record the version and review date. Leave unresolved behavior identified for the reader rather than guessing.

## Keep the guides current

A software change that alters a screen or saved state should update its guide in the same change. When a release is published, check affected screenshots, configuration values, and external links. Clinic staff should verify the application descriptions, junior technical staff should try operator procedures, and contributors should check developer instructions. [Contributing to the wiki](Contributing-to-the-wiki) explains the editing and licensing rules.

This review queue is about validating and maintaining the written site. The 2026.08 source was read to prepare the guides; CARLOS was not built or run during this writing pass.
