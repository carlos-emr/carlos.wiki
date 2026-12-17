# Running CARLOS yourself

[Home](Home) / [Technical documentation](Technical-documentation) / Running CARLOS

Choose the row that matches your starting point. If you’re new to managing a server, [learn the basics](Server-basics) or [compare the setup options](Installation-paths) first.

**Finished a new installation?** [Check the first sign-in](After-installation) and [link each staff account](Staff-account-map). For a migration, complete [the receiving server checks](Receiver-checks) before opening access.

## Start here

| What you have | Open first | Check the result |
| --- | --- | --- |
| A new Ubuntu 26.04 server | [Install CARLOS](Installation-and-deployment) | [Check the running system](Installation-and-deployment#check-the-running-system) |
| OSCAR19 backups | [Migrate from OSCAR19](Migrating-from-OSCAR19) | [Review the imported clinic](Migrating-from-OSCAR19#8-start-carlos-and-check-the-migrated-clinic) |
| An older CARLOS version | [Upgrade CARLOS](Upgrades-and-migration) | [Compare before and after](Upgrade-comparison) |
| A replacement server | [Move CARLOS](Installation-paths#i-am-replacing-a-server) | [Rehearse a restore](Restore-rehearsal) |
| A CDS transfer package | [Import records](CDS-import-and-reconciliation) | [Compare attachments](Demo-transfer-inventory) |
| An upgrade that stopped | [Find the recovery steps](Upgrade-recovery) | [Check interrupted work](Downtime-and-return-to-service) |

**Moving from OSCAR19?** Choose the matching billing province, decline demonstration data and complete the experimental import on the unused CARLOS installation **before first sign-in**.

[Check upgrade compatibility](Upgrade-compatibility) · [Set up backups](Backups-and-recovery) · [Check the clinic screens](Workstation-checks)

**Keep these beside the terminal** · [All installer dialogs](Installer-questions) · [Migration handover](Migration-handover) · [Import rehearsal](Demo-migration-check) · [Where an upgrade stopped](Demo-upgrade-stop) · [Reopen a restored chart](Restore-rehearsal#open-the-restored-chart-on-the-receiving-server)

## What to expect from these guides

Procedures say where to run a command, what result to expect, and what to check in the browser afterward. Reference pages collect settings and commands when you need a quick answer. For work that changes data or takes CARLOS offline, agree on a recovery path before starting.

Compare the build shown in **About** with the [release notes](Release-notes) and [beta11 validation record](Validation-record). Your province, permissions and clinic settings can change the available options.

## Learn and prepare

- [Server basics](Server-basics) — an introduction to the environment.
- [Requirements and compatibility](Requirements-and-compatibility) — reference for choosing and checking a setup.
- [Install CARLOS on Ubuntu](Installation-and-deployment) — the guided setup path, from preflight checks through first sign-in.
- [Download and verify packages](Download-and-verify-packages) — inventory, checksums, provenance and apt preview.
- [Answer the installer questions](Installer-questions) — eight questions, four conditional dialogs and an illustrated download.
- [Migrate from OSCAR19](Migrating-from-OSCAR19) — a complete walkthrough using existing backups and the built-in assessment, import, resume, and cleanup tools.
- [Data import and export](Data-import-and-export) covers transfer planning and verification.
- [CDS export and handoff](CDS-export-and-handoff) shows how to prepare a package for another clinic.
- [Contact number conversion](Phone-and-fax-review) explains how to check imported phone and fax numbers.

## Operate and maintain

- [Routine server maintenance](Routine-maintenance) — recurring checks and responsibilities.
- [Backups and recovery](Backups-and-recovery) — backup and restore procedures.
- [Upgrade CARLOS](Upgrades-and-migration) walks through changing versions on an existing server.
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

[Prepare your clinic](Preparing-your-clinic) before opening the new installation to staff. [Clinic administration](Clinic-administration) covers settings inside CARLOS, such as staff accounts and schedules. The [developer guide](Developer-guide) covers changing the software.

[Get help](Help-and-support) · [Glossary](Glossary) · [All topics](Contents)

## Check the result with clinic staff

- [Check the clinic screens after an install or upgrade](Workstation-checks)
- [Where do I change that setting?](Clinic-settings)
- [Find a missing sender and review failed emails](Outgoing-email)

## Get from setup to a working day sheet

- [From the last installer dialog to a working sign-in](After-installation)
- [Read a service check before handing over the browser](Read-the-service-check)
- [Which server am I checking after a move?](Receiver-checks)

## Check the handover and recovery point

- [What will staff be able to open after a move?](Move-decision)
- [Check a CARLOS restore from the backup to the browser](Recovery-checkpoints)
- [How much room does a recovery need?](Backup-sizes)
- [The service is active. Can staff sign in yet?](Service-startup)
