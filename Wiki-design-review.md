# Review navigation, readability and images

[Home](Home) / [Contribute](Contributing-to-the-wiki) / [Writing guide](Writing-guide)

From [Home](Home), check that [installation](Installation-and-deployment), [OSCAR19 migration](Migrating-from-OSCAR19) and [upgrades](Upgrades-and-migration) each take one click. Try each section link with the sidebar hidden, including [Developers](Developer-guide). [Contents](Contents) lists every guide. The sidebar links to twelve overviews and keeps Home, Contents and Get help together.

## Try these routes after editing

| Reader | Start | Successful result |
| --- | --- | --- |
| New receptionist | [First day](Your-first-day) | Can identify the correct record, edit an address and check both slots after moving an appointment. |
| Covering doctor | [Results](Laboratory-results-and-reports) | Can find a correction, check who received it and arrange a dated follow-up. |
| Clinic lead | [Clinic administration](Clinic-administration) | Can verify role assignment, program visibility and the scope of a security report. |
| Operator | [Running CARLOS](System-administration) | Can choose between a new install, an upgrade, a transfer and recovery. |
| Developer | [Developer guide](Developer-guide) | Can trace a guide to a release-specific reference and identify a relevant test. |

## Ten tasks from Home

[Print the facilitator sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Navigation-review.pdf). Give one task at a time without menu hints. Note the first click, time to the answer, wrong turns and wording the reader expected. Try the previous and current layouts in alternate orders. Use the same task list on a narrow screen.

| Reader’s task | Example destination |
| --- | --- |
| Locate a moved booking | [Move or copy](Move-or-copy) |
| Locate a saved note | [Browse Notes](Browse-notes) |
| Find an earlier eForm | [Earlier forms](Tip-older-form) |
| Locate a completed reminder | [Completed ticklers](Tip-completed-ticklers) |
| Compare report versions | [Original and correction](Demo-report-versions) |
| Find an Ontario return | [Ontario returns](Ontario-returns) |
| Check a BC payment | [BC payments](BC-payments) |
| Find appointment defaults | [Appointment types](Appointment-type-defaults) |
| Choose the upgrade path | [Upgrade runbook](Upgrades-and-migration) |
| Find the next step after a failed check | [Recovery](Upgrade-recovery) |

The proposed target is at least nine destinations in 30 seconds each without hints. Aim for two clicks from Home. The automated route check establishes that links exist. Reader timing still requires observation.

## Include readers setting up a server

[Print all 13 tasks on one page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Navigation-check.pdf). Give the reader the task before showing the expected route. Use a fresh copy for each person. Keep the three additional results separate so the original ten remain comparable.

| Ask the reader to find | Route checked from Home | Links followed |
|---|---|---:|
| Installing on Ubuntu | [Install CARLOS on Ubuntu 26.04](Installation-and-deployment) | 1 |
| Bringing an OSCAR19 backup | [Migrate from OSCAR19](Migrating-from-OSCAR19) | 1 |
| Checking a replacement server | [Server setup](System-administration) → [Check a backup on a second host](Restore-rehearsal) | 2 |

**Automated check, December 16, 2026.** Chromium followed all thirteen routes from the existing Home page. The longest used two links. Keyboard checks visited the Home and sidebar links at desktop and phone widths and with the desktop page zoomed. These are navigation checks. No timed reader sessions have been recorded for this revision.

## Check the rendered pages

- With the keyboard, follow a sidebar topic, a task link and a section bookmark. Tab to a sample disclosure, expand it and read the contents. Return to Home from the footer.
- Use headings in sequence. Verify the actual target of each section link, especially after changing punctuation or a title. Preserve filenames used in other guides.
- Test at a narrow width and with zoom. Keep the action and expected result in prose if a table or screenshot would need horizontal scrolling. Provide a route to the original image in the [image index](Screenshot-capture-queue).
- Use meaningful labels, text alternatives and explicit state names. A colour or icon alone can be ambiguous.
- Check images at full size. Confirm the build, province, fictional data, and absence of private details in adjacent windows. Replace the image when a label or outcome changes.
- Check repository links at the revision they name. Link release-dependent details to a specific revision and use [the validation record](Validation-record) for scope and known gaps.

[GitHub sidebar and footer](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki) · [Collapsible sections](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections)

## Check the sign-in routes

Start at [Home](Home) with no article open. Follow the visible links in each row. Confirm the destination heading, then try the first instruction on a training copy if you have the required access. A browser link check ends at the heading.

| Starting link | What to find |
| --- | --- |
| [First five minutes](Your-first-day) | Find the three sign-in fields before a schedule appears. |
| [Getting started](Getting-started) | Open [Sign in and navigate](Signing-in-and-navigation) and find the password prompt. |
| [Guided demos](Guided-demos) | Try [one complete session](Demo-first-session) without choosing a record. |
| [Guided demos](Guided-demos) | Find [two local searches](Demo-local-pair) without installing a template. |
| [Front desk](Office-staff) | Compare the [search criteria](Search-criteria). |
| [Chart](Clinical-staff) | Locate the [chart map](Chart-map). |
| [Inbox](Laboratory-results-and-reports) | Find the [search panel](Inbox-search-panel). |
| [Forms and eForms](Forms-and-eForms) | Compare [the document entry choices](Document-entry-choices). |
| [Billing](Billing-and-payments) | Choose the [matching province](Billing-by-province). |
| [Server](System-administration) | Find the [first checks after installation](After-installation). |
| [Clinic settings](Clinic-settings) | Find the [account and provider links](Staff-account-map). |
| [Developers](Developer-guide) | Locate [the four browser checks](Developer-screen-tests). |

[Print the review sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Guide-review.pdf) · [Repeat the review](Developer-review-route)
