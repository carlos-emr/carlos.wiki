# Welcome to the CARLOS wiki

<a name="carlos-guides"></a><a name="carlos--clinic-and-technical-guides"></a>

This is your handbook for CARLOS, an open-source electronic medical record (EMR). If it’s your first day, [take a five-minute tour](Your-first-day) from the schedule to a patient’s chart. You can follow the screenshots without signing in.

**[Getting started](Getting-started)** · [Browse sections](#browse-by-section) · [Demos](Guided-demos) · [Quick answers](Quick-tips) · [All topics](Contents) · [Get help](Help-and-support)

<a name="set-up-and-maintain-carlos"></a>

## Installation, migration and upgrades

- **[Install CARLOS on Ubuntu 26.04](Installation-and-deployment)** for a new clinic or [set up a practice copy](Installation-paths#i-want-a-practice-copy) with fictional patients.
- **[Migrate from OSCAR19](Migrating-from-OSCAR19)** using your database backup, documents and settings. Run the experimental import on an unused CARLOS installation **before first sign-in**.
- **[Upgrade CARLOS](Upgrades-and-migration)** on your existing server. If an upgrade stopped, [find the recovery steps](Upgrade-recovery).

[Move to a new server](Installation-paths#i-am-replacing-a-server) · [Import a CDS package](CDS-import-and-reconciliation) · [Compare all setup options](Installation-paths)

<a name="where-do-i-find-it"></a>

## Browse by section

| Section | Common tasks |
| :--- | :--- |
| **[Front desk](Office-staff)** | [Book or move an appointment](Appointments-and-schedules) · [Find a patient](Patient-registration) |
| **[Chart and Rx](Clinical-staff)** | [Find a saved note](Browse-notes) · [Prescription profile](Rx-profile-views) |
| **[Inbox and messages](Laboratory-results-and-reports)** | [Check a result’s status](Inbox-item-status) · [Messages and ticklers](Messages-and-ticklers) |
| **[Documents and forms](Forms-and-eForms)** | [File a document](Documents-and-faxes) · [Find a saved eForm](Tip-saved-eform) |
| **[Billing](Billing-and-payments)** | [Ontario billing](Ontario-billing) · [BC billing](BC-billing) |
| **[Reports and data](Reporting-and-data-quality)** | [Run a report](Report-by-template) · [Check a total](Tip-report-counts) |
| **[Clinic settings](Clinic-settings)** | [Set up a schedule](Build-a-provider-schedule) · [Staff accounts](Accounts-roles-and-access) |
| **[Server setup](System-administration)** | [Check requirements](Requirements-and-compatibility) · [Back up and restore](Backups-and-recovery) |
| **[Developers](Developer-guide)** | [Set up a local copy](Development-environment) · [Make your first change](Your-first-code-change) |

<a name="look-up-a-control"></a>

## A first look at the schedule

See the letters beside Jo’s name? **M** opens the Master Record, **E** opens the eChart and **Rx** opens the prescription profile. All three take you to the same fictional patient.

[![Jo Example-Robin’s search result on the schedule with M, E and Rx shortcuts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-home-jo-shortcuts.png)](Your-first-day)

[Follow Jo from the schedule to the chart](Patient-visit-walkthrough) · [Browse screenshots by task](Screenshot-capture-queue)

<a name="check-your-version"></a>

**2026.08.0-beta11 candidate** · [What we tested](Validation-record) · Menus vary by account, province and clinic settings.
