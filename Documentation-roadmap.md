# Documentation roadmap

[Home](Home) / [Contents](Contents)

This wiki begins with navigation, section overviews, and short topic stubs. The proposed sequence below prioritizes daily work and operating the application, then expands into deeper reference material.

**On this page:** [Writing order](#proposed-writing-order) · [Page status](#page-status) · [Completion standard](#what-a-completed-guide-should-include)

The two main audiences are [Using CARLOS](Using-CARLOS) and [Technical documentation](Technical-documentation). Technical guides have separate paths for running the application and developing it. Each stage below can draw on contributors from either audience.

## Proposed writing order

| Stage | Focus | Initial deliverables |
| --- | --- | --- |
| **1 · First steps and daily work** | Help staff get oriented and complete common tasks. | [First-day checklist](Your-first-day), [patient visit walkthrough](Patient-visit-walkthrough), [sign-in and navigation](Signing-in-and-navigation), [patient registration](Patient-registration), [appointments](Appointments-and-schedules), and [chart and encounter basics](Patient-chart-and-encounters). |
| **2 · Running a clinic** | Document shared workflows and local administration. | [Clinic launch preparation](Preparing-your-clinic), [results review](Laboratory-results-and-reports), [messages and ticklers](Messages-and-ticklers), [documents and faxes](Documents-and-faxes), [billing](Billing-and-payments), and [staff access](Accounts-roles-and-access). |
| **3 · Operating the service** | Make installation and maintenance references easier to use. | [Server basics](Server-basics), [requirements](Requirements-and-compatibility), [installation](Installation-and-deployment), [backup and restore runbooks](Backups-and-recovery), [upgrade checklist](Upgrades-and-migration), [routine maintenance](Routine-maintenance), and [troubleshooting](Monitoring-and-troubleshooting). |
| **4 · Clinical and technical depth** | Complete the remaining topic guides and contributor references. | [Clinical guides](Clinical-staff), [clinic configuration](Clinic-configuration), [integrations](Integrations-and-services), [configuration reference](Server-configuration-reference), [data transfer](Data-import-and-export), and the [first code change](Your-first-code-change). |
| **5 · Learning and ongoing maintenance** | Help teams train colleagues and keep guidance current. | [Quick-reference sheets](Training-and-quick-reference), illustrated examples, [release summaries](Release-notes), glossary additions, and recurring documentation review. |

This is a proposed order, not a release commitment. Clinic needs and contributor availability can guide what is written next.

Write [common-problem guidance](Common-problems) alongside each daily-work guide. Prepare [downtime and return-to-service coordination](Downtime-and-return-to-service) alongside clinic launch and recovery material.

Use tutorials for initial learning, focused task guides for daily work, and separate reference or explanation pages for deeper information. The [comparison review](Wiki-design-review#comparison-with-other-documentation) records the sources and reasons for this structure.

## Page status

- **Starter page:** scope and related links exist; detailed instructions still need to be written.
- **Draft guide:** instructions exist and await verification.
- **Reviewed guide:** instructions have been checked against a named CARLOS version and configuration, with a review date recorded.

```mermaid
flowchart LR
    A["Starter: define scope"] --> B["Draft: write the guide"]
    B --> C["Review with an intended reader"]
    C --> D["Reviewed: record version and date"]
    D --> E["Recheck when the application changes"]
    E --> B
```

A page moves from scope to draft, then through reader review. Record the checked version and review date when it is ready. Recheck the guide when relevant application behaviour changes.

The topic guides currently remain at the starter stage. The home page, contents, and section overviews provide the navigation; help and reference pages contain initial supporting material.

## What a completed guide should include

A clear audience and outcome, prerequisites and permissions, verified steps, expected results, common problems, and related links. Screenshots and examples should use fictional data. Record the checked version, configuration, and review date.

For the writing and review process, see [Contributing to the wiki](Contributing-to-the-wiki) and the [writing guide](Writing-guide). The [design review](Wiki-design-review) records navigation decisions and remaining publication checks.
