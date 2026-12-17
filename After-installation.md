# From the last installer dialog to a working sign-in

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

Just finished the [DEB questions](Installer-questions)? Before opening a browser, decide which of these machines you’re sitting at.

| This machine is for | Start here |
|---|---|
| An OSCAR19 import | **Stop before the first sign-in.** Keep the receiver unused. Follow [migration handover](Migration-handover) and [import and verification](Migrating-from-OSCAR19). |
| A restored CARLOS clinic | Follow the [restore rehearsal](Restore-rehearsal). Compare an existing file and account on the receiver before cutover. |
| An upgrade on the same host | Use the [upgrade comparison](Upgrade-comparison) and existing accounts. |
| A new, empty clinic | Continue below with the installer operator. The practice records won’t appear. |
| A demonstration copy | Continue below on the isolated machine. After the first login, [check the practice data](Practice-setup). |

**Which login will work?** The credentials from a fresh install apply to its original database. After a restore, use an approved account from the restored clinic. After an import, use the [new import administrator](Migrating-from-OSCAR19#8-start-carlos-and-check-the-migrated-clinic). On an upgrade, keep using the existing accounts.

## At the server

Finish [steps 4 and 5](Installation-and-deployment#check-the-running-system), including service checks, the clinic address, certificate and backups. If setup reported a problem, use [the incomplete installation notice](Installer-questions#why-is-carlos-still-unavailable) first.

![Package check at the end of the new installation with the backup notes still visible](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-insthealthy.png)

When initial administrator details were generated, the [first-account instructions](Installation-and-deployment#secure-the-first-account) tell the operator where to find them privately. This picture shows the file details only.

![Location and permissions of the installer’s initial administrator file without its contents](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-adminloc.png)

## At the browser

Use the clinic address supplied by the operator. Confirm the expected site and certificate. The operator makes the first administrative sign-in using the three separate values.

![The three empty initial sign-in fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-your-first-day-arrform.png)

On our new installation CARLOS showed **Change your password**. The initial password goes in the first field. Enter the replacement twice and choose **Update**. Keep the whole exchange private.

![First sign-in on the empty installation before any private values were entered](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-signing-in-and-navigation-firstprompt.png)

![Old password, new password, confirmation and Update](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-signing-in-and-navigation-firstfields.png)

We signed in again with the changed password. Here’s the new schedule with demonstration data switched off.

![Initial administrator’s day sheet on a fresh installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-first-session-emptyday.png)

**Search** for the fictional name we used in the guide returned no match. This is a useful screen check. It doesn’t establish that a database is empty.

![No Example-Robin result on this new system](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-first-session-emptylist.png)

## Hand over to a member of staff

The installer account belongs to the setup exercise. [Set up the person’s own access](Staff-account-map) and sign out. Have the member of staff [sign in](Your-first-day) and find the expected site, menu and provider. On an isolated practice machine they can also [check a sample document](Workstation-checks). Keep a record of any missing function before allowing routine use.

[Print the handover sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Account-handover.pdf) · [What ran on the candidate](Validation-record)

[Install CARLOS on Ubuntu 26.04](Installation-and-deployment) · [Set up, change or close a staff account](Accounts-roles-and-access) · [Prepare your clinic for CARLOS](Preparing-your-clinic)
