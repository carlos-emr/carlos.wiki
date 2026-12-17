# Choose the right starting point for your server

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

**For the person installing CARLOS.** Start with one question. Is there a database or a document store you need to keep?

| What you have | Where to start | Your first checkpoint |
| --- | --- | --- |
| A spare server for practice | [Demonstration copy](#i-want-a-practice-copy) | Isolated machine, fictional data |
| A new clinic with no records to load | [Empty installation](#i-want-an-empty-clinic) | Correct province, demo data off |
| An existing packaged CARLOS server | [Upgrade](Upgrades-and-migration) | Recoverable database, files and settings |
| A new host replacing an old one | [Restore or move](#i-am-replacing-a-server) | Matching versions, keys and recovery point |
| An OSCAR19 archive | [Import to an unused target](Migrating-from-OSCAR19) | Compatible source and matching province |
| A structured transfer package | [CDS import](CDS-import-and-reconciliation) | Registered source, inventory and maintenance plan |
| An unfinished installation or upgrade | [Find the last successful step](Upgrade-recovery) | First failure and last possible write |

## Check what is already there

Run on the intended Ubuntu server. These commands only read information.

```bash
. /etc/os-release && echo "$PRETTY_NAME"
dpkg --print-architecture
dpkg-query -W carlos-emr carlos-emr-drugref carlos-ctl
df -h /var /usr
```

On a new host the package query can report missing packages. If you see versions, investigate the installation before doing anything to the database. Missing packages alone do not establish that there are no records on disk.

![Ubuntu 26.04 host checks with the architecture, CPU count and memory](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/ubuntu.png)

**Release check.** These pages cover the **2026.08.0-beta11 candidate**. The training build carries `+wikidemo1`. [Check publication and package verification](Download-and-verify-packages) before using a release. Keep all the chosen files and checksum companions in an otherwise empty directory.

## I want a practice copy

Use a disposable Ubuntu 26.04 amd64 machine isolated from clinic data, external delivery services and public access. The demonstration dataset has known accounts. Follow the [six installation steps](Installation-and-deployment). The two decisions below change what you can practise.

1. At **Billing province**, choose **on** for the Ontario examples or **bc** for the BC examples. Set up separate installations if you need both.
2. At **Demonstration data**, choose **Yes** only for this isolated copy. The picture shows the default before making the choice.

![The province prompt before creating the database](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-province.png)

![Demonstration data prompt with No as the default](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-demo.png)

After [checks at the server](After-installation#at-the-server) and [first sign-in](Installation-and-deployment#secure-the-first-account), [prepare the practice clinic](Practice-clinic). Jo, Ari and the Desk forms are extra examples. A new demonstration database will have different names and numbers.

## I want an empty clinic

Have the final DNS name, intended network address, certificate plan and billing province ready. Check the server and storage requirements before installing. Keep [the prompts](Installer-questions) open alongside the [installation guide](Installation-and-deployment).

![Host name question in the installer](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-hostname.png)

Use **No** for demonstration data. Keep the initial administrator details private. Verify the certificate, backups and named accounts before handover. Confirm the time zone by looking at a known time from the workstation. [Check the empty installation in a browser](After-installation#at-the-browser) if no import or restore is planned.

![Service states and the nginx configuration check on the test installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/services.png)

**Loading an OSCAR19 archive?** Stop before the first interactive sign-in and complete the [migration checks](Migrating-from-OSCAR19) on the unused target. An import has its own recovery points.

## I am replacing a server

Start with the installed version, matching configuration, backup identifiers and original documents. Keep the old installation available for recovery and prevent both copies accepting writes. [Rehearse the data restore](Restore-rehearsal) and validate the application with [workstation checks](Workstation-checks) before a cutover. If you also need to change versions, plan and verify the [upgrade](Upgrades-and-migration) separately.

[Server basics](Server-basics) · [Answer the CARLOS installer questions](Installer-questions) · [Download and verify the Debian packages](Download-and-verify-packages)

[Bringing existing records? Choose an import, an upgrade or a restore](Move-decision).
