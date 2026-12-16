# Running CARLOS yourself

[Home](Home) / [Technical documentation](Technical-documentation) / Running CARLOS

If you look after the server that runs CARLOS, begin here. You can start with basic computer experience: [Server basics](Server-basics) explains the services, terminal, and first checks before you install or change anything. The guides then take you through preparation, installation, backups, upgrades, and troubleshooting. Work with the clinic when a change affects care or availability.

[CDS exports](CDS-export-and-handoff) · [CDS imports](CDS-import-and-reconciliation) · [Contact number conversion](Phone-and-fax-review)

**Already running CARLOS?** [Upgrade step by step](Upgrades-and-migration) · [Check compatibility](Upgrade-compatibility) · [Recover a failed upgrade](Upgrade-recovery)

## Start here

| The job | Open first | Check the result |
| --- | --- | --- |
| New or demonstration server | [Choose a starting point](Installation-paths) | [First sign-in](Installation-and-deployment#secure-the-first-account) |
| Version change | [Upgrade runbook](Upgrades-and-migration) | [Before and after](Upgrade-comparison) |
| Server replacement | [Restore rehearsal](Restore-rehearsal) | [Workstation checks](Workstation-checks) |
| A check failed | [Recovery decisions](Upgrade-recovery) | [Reconcile interrupted work](Downtime-and-return-to-service) |

1. [Learn the server basics](Server-basics): understand the parts of an installation and where you will run commands.
2. [Check requirements and compatibility](Requirements-and-compatibility), then [install CARLOS on Ubuntu](Installation-and-deployment): prepare the host, install the matching packages, and check the result.
3. [Set up backups and practise recovery](Backups-and-recovery): make sure you can restore the data and get CARLOS running again.
4. If moving an OSCAR19 clinic, follow [Migrate from OSCAR19](Migrating-from-OSCAR19) before signing in to the unused target. Work with the clinic on [getting ready to use CARLOS](Preparing-your-clinic) and other [data transfers](Data-import-and-export) before live use.
5. Plan [regular maintenance](Routine-maintenance) and learn [how to investigate problems](Monitoring-and-troubleshooting).

## What to expect from these guides

Procedures say where to run a command, what result to expect, and what to check in the browser afterward. Reference pages collect settings and commands when you need a quick answer. For work that changes data or takes CARLOS offline, agree on a recovery path before starting.

Compare the build shown in **About** with the [release notes](Release-notes) and [beta11 validation record](Validation-record). Your province, permissions and clinic settings can change the available options.

## Learn and prepare

- [Server basics](Server-basics) — an introduction to the environment.
- [Requirements and compatibility](Requirements-and-compatibility) — reference for choosing and checking a setup.
- [Install CARLOS on Ubuntu](Installation-and-deployment) — the guided setup path, from preflight checks through first sign-in.
- [Download and verify packages](Download-and-verify-packages) — inventory, checksums, provenance and apt preview.
- [Answer the installer questions](Installer-questions) — eight screens with the decisions to make at each one.
- [Migrate from OSCAR19](Migrating-from-OSCAR19) — a complete walkthrough using existing backups and the built-in assessment, import, resume, and cleanup tools.
- [Data import and export](Data-import-and-export) — planning and validating a transfer.

## Operate and maintain

- [Routine server maintenance](Routine-maintenance) — recurring checks and responsibilities.
- [Backups and recovery](Backups-and-recovery) — backup and restore procedures.
- [Upgrades and migration](Upgrades-and-migration) — changing a release or moving an installation.
- [Monitoring and troubleshooting](Monitoring-and-troubleshooting) — investigating symptoms and failures.
- [Performance and capacity](Performance-and-capacity) — slow responses, resource use, and growth.
- [Server security](Server-security) — deployment access, updates, and security practices.

## Look up configuration

- [carlos.properties](Carlos-properties-reference) lists application settings and their scope.
- [Administration commands](Administration-command-reference) — what to run, what it changes, and how to read the result.
- [Server configuration reference](Server-configuration-reference) — settings, defaults, and how changes take effect.
- [Integrations and services](Integrations-and-services) — configuration and checks for supporting services.

For the full reference list, see [Technical reference](Technical-reference).

## Work with your clinic team

[Clinic administration](Clinic-administration) covers settings inside CARLOS, such as staff accounts and schedules. The [developer guide](Developer-guide) covers changing the software.

[Get help](Help-and-support) · [Glossary](Glossary) · [All topics](Contents)

## Check the result with clinic staff

- [Check the clinic screens after an install or upgrade](Workstation-checks)
- [Where do I change that setting?](Clinic-settings)
- [Find a missing sender and review failed emails](Outgoing-email)
