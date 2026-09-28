# Documentation roadmap

[Home](Home) / [Contents](Contents)

The wiki’s structure is in place; most of the guides still need writing. The order below starts with everyday clinic tasks and the work needed to run CARLOS.

**On this page:** [Writing order](#proposed-writing-order) · [Next areas](#next-areas-to-cover) · [Page status](#page-status) · [Completion standard](#what-a-completed-guide-should-include)

The guides are grouped under [Using CARLOS](Using-CARLOS) and [Technical documentation](Technical-documentation). Technical guides have separate paths for running the application and developing it. Clinic staff and technical contributors can work on these stages together.

## Proposed writing order

| Stage | Focus | Guides to write |
| --- | --- | --- |
| **1 · First steps and daily work** | Help staff get oriented and complete common tasks. | [First-day checklist](Your-first-day), [patient visit walkthrough](Patient-visit-walkthrough), [sign-in and navigation](Signing-in-and-navigation), [patient registration](Patient-registration), [appointments](Appointments-and-schedules), and [chart and encounter basics](Patient-chart-and-encounters). |
| **2 · Running a clinic** | Document shared workflows and local administration. | [Clinic launch preparation](Preparing-your-clinic), [results review](Laboratory-results-and-reports), [messages and ticklers](Messages-and-ticklers), [documents and faxes](Documents-and-faxes), [billing](Billing-and-payments), and [staff access](Accounts-roles-and-access). |
| **3 · Operating the service** | Make installation and maintenance references easier to use. | [Server basics](Server-basics), [requirements](Requirements-and-compatibility), [installation](Installation-and-deployment), [backup and restore runbooks](Backups-and-recovery), [upgrade checklist](Upgrades-and-migration), [routine maintenance](Routine-maintenance), and [troubleshooting](Monitoring-and-troubleshooting). |
| **4 · Clinical and technical depth** | Complete the remaining topic guides and contributor references. | [Clinical guides](Clinical-staff), [clinic configuration](Clinic-configuration), [integrations](Integrations-and-services), [configuration reference](Server-configuration-reference), [data transfer](Data-import-and-export), and the [first code change](Your-first-code-change). |
| **5 · Everyday reference and updates** | Give staff instructions they can use while working and keep them current. | [Quick-reference sheets](Training-and-quick-reference), illustrated steps, [release summaries](Release-notes), glossary additions, and recurring documentation review. |

This order can change as clinics raise questions and contributors take on topics.

Add [help with common problems](Common-problems) as each task guide is written. Work on [outage guidance](Downtime-and-return-to-service) alongside clinic setup and recovery guides.

Write walkthroughs in the order work happens in clinic, with focused task guides for individual jobs. Keep reference material and longer explanations on separate pages. The [design review](Wiki-design-review#outline-improvements) records the reasons for this structure.

## Next areas to cover

- **Work between visits:** [patient contact](Patient-contact-and-follow-up), [follow-up and cover](Follow-up-and-team-coverage), and [chart corrections](Chart-corrections).
- **Patient records:** [requests for copies](Patient-record-requests), including review, preparation, delivery, and a record of the release.
- **Clinic setup:** [forms and templates](Form-template-management), alongside accounts, scheduling, and reporting.
- **Server reference:** [administration commands](Administration-command-reference) and [performance](Performance-and-capacity).
- **Development:** [authentication and permissions](Authentication-and-permissions) and [release maintenance](Release-and-maintenance-process).

Use [Clinic workflows](Clinic-workflows) and [Technical reference](Technical-reference) to keep these topics connected to the existing guides.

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

The topic guides are currently starter pages. The expanded outlines name the work to document; they do not contain verified procedures.

## What a completed guide should include

Say who the guide is for, what they need, and what they’ll be able to do. Include checked steps, the expected result, common problems, and related links. Screenshots and examples should use fictional data. Record the checked version, configuration, and review date.

For the writing and review process, see [Contributing to the wiki](Contributing-to-the-wiki) and the [writing guide](Writing-guide). The [design review](Wiki-design-review) records navigation decisions and remaining publication checks.
