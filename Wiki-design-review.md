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

**Automated route check.** Chromium followed all thirteen routes from the existing Home page. The longest used two links. Keyboard checks visited the Home and sidebar links at desktop and phone widths and with the desktop page zoomed. These are navigation checks. No timed reader sessions have been recorded for this revision.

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

## Check the task at the destination

Start at [Home](Home) for each row. Follow the links through the **article body**. At the destination, check the named screen and its result against the picture or example. Use a disposable copy if you need to repeat a change. The first 52 rows retain the earlier routes. The remaining rows exercise the new demos, corrected destinations and developer setup. The full Search route is already in the first set.

An automated visit can check the links, headings and images. Check the [application evidence](Validation-record#current-results-and-open-questions) separately. Record a reader’s first click, time and wrong turns only during an observed trial.

| Route from Home | Start with | Check at the end |
|---|---|---|
| [Getting started with CARLOS](Getting-started) → [Why am I being asked for another code?](Verification-code) | Enrolled practice login | Tell the verification screen from the PIN box |
| [Getting started with CARLOS](Getting-started) → [Why does my colleague see different menu labels?](Browser-language) | Two browser languages | Match the same menu item in both windows |
| [Getting started with CARLOS](Getting-started) → [Which keys open which window on the schedule?](Keyboard-on-schedule) | Schedule open | Use the displayed key to open a window and return |
| [Where do I change that setting?](Clinic-settings) → [What will this person see at the next login?](Sign-in-settings) | Staff login selected | Check Enable MFA after reopening |
| [Where do I change that setting?](Clinic-settings) → [Put a clinic notice below the sign-in button](Account-agreement) | Administrator and training notice | Read the saved setting for the next login |
| [72 guided demos for your practice clinic](Guided-demos) → [What does the clinic notice look like before sign-in?](Demo-agreement) | Practice agreement | Find the notice under the login button |
| [72 guided demos for your practice clinic](Guided-demos) → [Find the same Search button in English and French](Demo-language) | English and French profiles | Open Search and Recherche |
| [72 guided demos for your practice clinic](Guided-demos) → [Try five shortcuts without changing a booking](Demo-keyboard) | Schedule open | Return to the original day without a new row |
| [72 guided demos for your practice clinic](Guided-demos) → [Whose name is on this booking?](Demo-provider-columns) | Practice booking | Match the booking provider against the other provider fields |
| [72 guided demos for your practice clinic](Guided-demos) → [Where did the 09:00 appointment go?](Demo-day-sheet-filter) | Known appointment | Restore a filtered row without editing it |
| [72 guided demos for your practice clinic](Guided-demos) → [Send one practice PDF and find it in another Inbox](Demo-document-handoff) | Two staff profiles | Open the handed-off PDF on the receiving side |
| [72 guided demos for your practice clinic](Guided-demos) → [Does the number on a BC invoice tell the whole story?](Demo-bc-sequences) | BC invoice pair | Compare both sequences with the two detail counts |
| [72 guided demos for your practice clinic](Guided-demos) → [Compare three BC reports for the same day](Demo-bc-report-pdfs) | BC practice reports | Follow one line across the three report choices |
| [72 guided demos for your practice clinic](Guided-demos) → [Follow one Ontario invoice through three windows](Demo-ontario-history) | Ontario practice invoice | Confirm a payment after refreshing the history |
| [72 guided demos for your practice clinic](Guided-demos) → [The labels are the same size. Why is the text different?](Demo-label-text) | Fictional record | Find the provider line on PDF Label |
| [72 guided demos for your practice clinic](Guided-demos) → [Open the same letter before and after a restore](Demo-recovery-letter) | Source and receiver | Match the letter contents on both |
| [Find your way around the front desk](Office-staff) → [Why is my Billing link called something else?](Clinic-screen-differences) | Ontario and BC copies | Compare the same Master Record links under the same role |
| [Find an incoming report in the Inbox](Laboratory-results-and-reports) → [I have a PDF. Which window should I check?](Document-destination) | Uploaded sample document | Find which list contains the file |
| [Find a bill or a payment](Billing-and-payments) → [Find a bill from the schedule’s Report menu](Ontario-report-centre) | Ontario provider and date range | Follow the invoice into the report |
| [Find a bill or a payment](Billing-and-payments) → [When Amount and Balance differ on a BC report](BC-report-balances) | BC adjustment sample | Locate 11.24 on the matching PDF and CSV lines |
| [Running CARLOS yourself](System-administration) → [What will staff be able to open after a move?](Move-decision) | Replacement host planned | Identify the cutoff and the writable server |
| [Running CARLOS yourself](System-administration) → [Check a CARLOS restore from the backup to the browser](Recovery-checkpoints) | Disposable receiver | Open a file as the application user |
| [Running CARLOS yourself](System-administration) → [How much room does a recovery need?](Backup-sizes) | Backup set available | Distinguish the reported sizes before planning storage |
| [Running CARLOS yourself](System-administration) → [The service is active. Can staff sign in yet?](Service-startup) | Service starting | Separate a running process from a usable sign-in |
| [Developing CARLOS](Developer-guide) → [Trace one booking and one PDF from the screen to the database](Developer-record-map) | Known practice document | Match record and document identifiers |
| [Developing CARLOS](Developer-guide) → [Follow a translated button from the browser to the JSP](Developer-label-check) | Pinned checkout | Trace the button label to its source |
| [Developing CARLOS](Developer-guide) → [Add a focused test for the Paste button](Developer-booking-test) | Unmodified test file | See six passes before adding a case |
| [Your first five minutes in CARLOS](Your-first-day) | Clinic address | Start at Sign in and locate Log Out |
| [Getting started with CARLOS](Getting-started) → [Sign in and navigate the day sheet](Signing-in-and-navigation) | Practice login | Identify the schedule owner and current account |
| [72 guided demos for your practice clinic](Guided-demos) → [From the sign-in page back to Sign in](Demo-first-session) | Empty training clinic | Close an empty search and sign out |
| [72 guided demos for your practice clinic](Guided-demos) → [Run the same report on two training copies](Demo-local-pair) | Two practice names | Use a built-in report without uploading XML |
| [Find your way around the front desk](Office-staff) → [Five searches for one fictional record](Search-criteria) | Populated search | Find a matching demographic number using full Search |
| [A closer look at the eChart](Clinical-staff) → [Read the eChart one area at a time](Chart-map) | Fictional chart | Locate a named section in the chart |
| [Find an incoming report in the Inbox](Laboratory-results-and-reports) → [What did the Inbox search include?](Inbox-search-panel) | Inbox access | Find the Search panel and its filters |
| [Forms and eForms](Forms-and-eForms) → [Add Document, Add Link or Add HTML?](Document-entry-choices) | Practice file | Choose the matching document entry screen |
| [Find a bill or a payment](Billing-and-payments) → [Start in the billing window your installation has](Billing-by-province) | Known province | Identify the appropriate local billing menu |
| [Running CARLOS yourself](System-administration) → [From the last installer dialog to a working sign-in](After-installation) | New or receiving server | Choose the correct first account or stop for import |
| [Where do I change that setting?](Clinic-settings) → [A provider, a sign-in and a role for the same person](Staff-account-map) | Administrator | Match a provider number across login and role |
| [Developing CARLOS](Developer-guide) → [Match four browser checks to the reader’s screen](Developer-screen-tests) | Installed test copy | Locate the four selected checks and their results |
| [Find your way around the front desk](Office-staff) → [What happens when I copy or cut a booking?](Move-or-copy) | Practice booking | Distinguish a move from a copy on the schedule |
| [Find and print one encounter note](Browse-notes) | Existing saved note | Find the saved version by author and date |
| [Quick answers for the clinic](Quick-tips) → [Why can I see an older eForm in only one window?](Tip-older-form) | Older form | Locate the previous instance by subject |
| [Quick answers for the clinic](Quick-tips) → [How do I find yesterday’s completed ticklers?](Tip-completed-ticklers) | Completed tickler | Show a completed row with matching filters |
| [Find an incoming report in the Inbox](Laboratory-results-and-reports) → [Open the correction and go back to the original](Demo-report-versions) | Two versions | Compare report status and recipients |
| [Find a bill or a payment](Billing-and-payments) → [Where did the rejected claim go?](Ontario-returns) | Ontario return | Find the payment date and read date |
| [Find a bill or a payment](Billing-and-payments) → [See a payment change a BC invoice](BC-payments) | BC invoice | Compare the balance before and after the practice payment |
| [Where do I change that setting?](Clinic-settings) → [Set the defaults for a booking type](Appointment-type-defaults) | Appointment type selected | Check the default in the new booking window |
| [Upgrade CARLOS on Ubuntu](Upgrades-and-migration) | Existing CARLOS server | Locate the backup cutoff before the upgrade |
| [When an upgrade stops or checks fail](Upgrade-recovery) | Interrupted upgrade | Distinguish simulation failure from iU |
| [Install CARLOS on Ubuntu 26.04](Installation-and-deployment) | New Ubuntu host | Identify the package gate and the practice data choice |
| [Migrate from OSCAR19 to CARLOS](Migrating-from-OSCAR19) | Unused OSCAR19 receiver | Find the no-go verdict and archive check |
| [Running CARLOS yourself](System-administration) → [Check a backup on a second host](Restore-rehearsal) | Independent receiver | Compare the served document with its original |
| [72 guided demos for your practice clinic](Guided-demos) → [The schedule returned to Sign in. What about my other windows?](Demo-session-ends) | Open patient windows | Find the same cancelled row after a new sign-in |
| [72 guided demos for your practice clinic](Guided-demos) → [Someone changed the record while I was editing](Demo-two-edits) | Two editors | Verify Pine Grove and the phone ending 0199 |
| [72 guided demos for your practice clinic](Guided-demos) → [I clicked twice. How many records did CARLOS save?](Demo-repeat-save) | Repeated submission | Identify the one matching registration |
| [72 guided demos for your practice clinic](Guided-demos) → [Why did Add Appointment disappear?](Demo-held-slot) | Two practice bookers | Identify the viewer who can book 09:00 |
| [72 guided demos for your practice clinic](Guided-demos) → [Two numbers on the Master Record, one result in Search](Demo-linked-records) | Linked pair | Compare both header numbers with the single search result |
| [72 guided demos for your practice clinic](Guided-demos) → [A staff member changes desks. What happens to their access?](Demo-staff-handover) | Temporary role | Find the original assignment after the second role is removed |
| [A closer look at the eChart](Clinical-staff) → [One patient, three windows](Patient-visit-walkthrough#e-opens-the-echart) | Record selected | Open the eChart using E |
| [Find an incoming report in the Inbox](Laboratory-results-and-reports) → [Find your way around the Inbox](Inbox-controls) | Day sheet available | Find the actual Inbox window |
| [One patient, three windows](Patient-visit-walkthrough) → [One birthday, two names and a single number](Demo-two-names#start-with-the-little-box) | Two similar names | Identify the small box below Schedule |
| [Developing CARLOS](Developer-guide) → [Development environment](Development-environment) | Local checkout | Find the versioned application directory and run one test |
