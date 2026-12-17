# Install CARLOS on Ubuntu 26.04

[Home](Home) / [Running CARLOS](System-administration) / New installation

Start here with a **new, dedicated Ubuntu 26.04 LTS amd64 server** and a terminal account with `sudo`. Run one step at a time. Already have records or a document store? [Choose the right path first](Installation-paths).

| Starting point | Path |
| --- | --- |
| I want to practise with fictional patients | Use an isolated, disposable machine. Choose **Yes** for demonstration data. |
| I want an empty database | Choose **No** for demonstration data. Follow all six steps. |
| I am moving an OSCAR19 clinic | Choose the matching province and **No** for demonstration data. Complete steps 1–5, then [import before first sign-in](Migrating-from-OSCAR19). |
| I am replacing a CARLOS server | [Check the restore path](Installation-paths#i-am-replacing-a-server) before selecting any packages. You’ll need the matching versions and a recoverable backup. |
| CARLOS is already installed | Follow [Upgrade CARLOS](Upgrades-and-migration). Keep the existing database and configuration. |

**Can I install beta 11 from GitHub?** Check [CARLOS releases](https://github.com/carlos-emr/carlos/releases) for the complete application set and [carlos-ctl releases](https://github.com/carlos-emr/carlos-ctl/releases) for the matching tool. The latest published pair we found was **beta 10** and **1.5.1**. The [beta 11 candidate](Validation-record) pictured here uses **1.5.2** and locally built application packages ending in `+wikidemo1`. If the required files or their verification evidence are missing, stop before changing the server. [Check the package set](Download-and-verify-packages#1-collect-one-release).

[1. Host](#before-you-download) · [2. Files](#download-and-check-one-release) · [3. Install](#install-the-packages-together) · [4. Verify](#check-the-running-system) · [5. Backups](#set-up-backups-and-the-certificate) · [6. Access](#secure-the-first-account) · [Help](#if-a-check-fails)

## Before you download

**1. Check the host.** Start with four cores, 8 GB RAM and 50 GB free. Allow extra space for records, uploaded files, backups and test restores. Planning separate storage? [Check filesystem support](Server-configuration-reference#check-storage-before-moving-data) before installation. Decide the DNS name, network interface, certificate method and billing province with the clinic.

```bash
. /etc/os-release && echo "$PRETTY_NAME"
dpkg --print-architecture
nproc
free -h
df -h /var /usr
sudo ss -ltnp '( sport = :80 or sport = :443 )'
```

![Example host reports Ubuntu 26.04.1 LTS, amd64, five CPUs and 17 GiB of memory](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/ubuntu.png)

*This earlier example shows one host. Read the version, architecture and available resources on yours. The terminal examples use an isolated root console. Use the commands printed in this guide.*

On a fresh host, expect no listener on 80 or 443. If either is occupied, identify its owner before continuing. Arrange HTTPS access on port 443 from the intended workstations. Let's Encrypt also needs public DNS and inbound port 80 for renewal.

```bash
sudo apt update
apt-cache policy tomcat11-common libtomcat11-java modsecurity-crs libnginx-mod-http-modsecurity
```

Check for four candidates and Tomcat libraries **at least `11.0.27~us1-0ubuntu1~26.04.1`**. If any are missing or too old, [fix the Ubuntu sources](Requirements-and-compatibility#check-package-sources-and-services) first. Leave the separate `tomcat11` service uninstalled.

### Two installations side by side

In our Ontario rehearsal the same Debian packages produced two quite different starting points. One had fictional records for practice. The second was kept empty for an import. The first difference to look for is the answer to **Demonstration data**.

| Check | Training copy | Empty clinic or OSCAR19 target |
| --- | --- | --- |
| Demonstration data | **Yes** on an isolated, disposable server only | **No** |
| After the package check | [Explore the training copy](Practice-clinic) | New clinic → finish setup. Migration → [review the handover](Migration-handover) |
| Before signing in | Use the approved practice account | For a migration, wait until the import and settings review are complete |

This is how we checked the OS and architecture on the receiving machine. The two disk paths shared the same volume. Their free space counts once. The small amount left in this disposable test container is **not** a sizing recommendation.

![Ubuntu 26.04.1 amd64 with the same filesystem listed for both disk paths](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-hostname11.png)

## Download and check one release

**2. [Download and verify the Debian packages](Download-and-verify-packages).** Use a new directory for one release. Keep the terminal there. A standard installation includes CARLOS, DrugRef, `carlos-ctl` and both matching ModSecurity packages.

**Before you install**, make sure the file checks succeeded and apt can resolve the complete set. If you changed terminals, return to that verified directory first. This previews the transaction without starting the installer.

```bash
pwd
ls -1 ./*.deb
sudo apt-get -s install --no-remove ./*.deb
```

The simulation should finish without a missing dependency or unexpected removal. A new host usually needs many supporting packages. [Check the package list](Download-and-verify-packages#3-preview-the-transaction) if the plan surprises you.

## Install the packages together

[Keep the full installer beside your terminal (PDF)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/CARLOS-DEB-installer.pdf) · [All 16 screenshots and text (ZIP)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/CARLOS-DEB-screenshots.zip)

### How to read the package list

Compare the two CARLOS versions. Our test packages include the local suffix `+wikidemo1`. The CLI has its own version number, as do the two ModSecurity packages. Do this comparison **after** verifying the downloads.

![Names and versions read from all five local training packages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-deblist.png)

We kept the simulation output in a file and picked out these five lines for the picture. Check the **whole** apt plan on your host, including dependencies, removals and errors.

![Five local package entries from the fresh Ubuntu installation simulation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-installplan.png)

**3. Install once.** Have your server name, intended address, province and certificate choice ready. Keep the [eight installer screens and answers](Installer-questions) open. Run the following from the verified directory and read the proposed changes before accepting.

```bash
sudo apt install --no-remove ./*.deb
```

Apt brings in OpenJDK 25, MariaDB 11.8, the Tomcat 11 libraries, nginx and the web application firewall. CARLOS supplies its private application service, the eForm rendering browser and scheduled backups. There is no separate WAR deployment.

**Pause at Billing province.** Pick `on` for Ontario, `bc` for British Columbia or `other` for the Ontario-based fallback. Changing province requires a new empty database. Choose **Yes** to randomize the initial administrator credentials. Keep demonstration data **off** unless this is a disposable training system.

![Billing province dialog with on, bc and other options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-province.png)

*Confirm the province before pressing Enter. It determines which tables the installer creates.*

Wait for apt to finish. A deployment message may remain on screen for several minutes. Leave the terminal open.

## Check the running system

**4. Verify the services and certificate.**

```bash
sudo dpkg --audit
sudo carlos-ctl check
sudo systemctl is-active mariadb nginx carlos-emr carlos-emr-render-browser
sudo nginx -t
sudo carlos-ctl cert status
```

Expect a silent package audit, passing checks, four `active` lines and a successful nginx test. Read warnings even when checks pass. A local backup warning needs attention in step 5.

![MariaDB, nginx, CARLOS and the rendering service all report active and nginx configuration passes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/services.png)

*The service results follow the order in the command.*

Confirm the latest PDF renderer startup at the application level as well. Look for `eForm browser renderer startup check passed.`

```bash
sudo carlos-ctl logs | grep -i "renderer startup check" | tail -n 1
```

<details>
<summary>Show a successful renderer check</summary>

![The rendering service is active and the application reports that its eForm browser startup check passed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/pdf-startup.png)

*Match the timestamp to the current deployment. If the line is absent, check the application and renderer journals before relying on PDF output.*

</details>

Open `https://your-server-name/` from an intended workstation, substituting your DNS name. With a loopback-only listener, check from the host or via the configured proxy. Confirm the CARLOS sign-in screen at `/carlos/`. Check certificate trust, name and expiry before entering credentials. [Certificate choices and replacement](Installer-questions#certificate-and-email) explain how to replace a temporary certificate.

### What did this server get?

On the receiving machine, the package answers said `on` and `false`. An independent count found zero patient rows. This read-only comparison was made before the first interactive login. The CARLOS importer's own checks still decide whether a target is unused.

![Ontario package settings with demonstration data off and zero patient rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-demoempty.png)

The practice copy has a different answer. Once you’ve checked the province and confirmed that this is a disposable training installation, [start the practice exercises](Practice-clinic). If the wrong dataset landed on a migration target, pause and prepare a fresh one.

A fresh health check can pass while still reporting that the first backup and restore drill haven’t run. Read those lines before the final summary.

![Fresh installation check with backup and restore drill reminders](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-insthealthy.png)

## Set up backups and the certificate

**5. Prove recovery and confirm certificate renewal.** Set the protected `RESTIC_REPOSITORY` in `/etc/carlos-emr/backup.env` to off-host storage. Secure separate copies of `RESTIC_PASSWORD` and the application encryption key. Arrange backup failure alerts. [Backups and recovery](Backups-and-recovery) covers the files, keys and recovery drill.

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
sudo carlos-ctl check
```

Check for a recent success and restore drill. The drill restores a database into scratch space. Also rehearse file, configuration and key recovery. Confirm a named person will monitor backups and certificate renewal.

> **OSCAR19 migration stops here.** Keep this target unused. Continue with [Migrate from OSCAR19](Migrating-from-OSCAR19) before anyone signs in.

### Ready for the first browser session?

**Go back to the choice you made at the top.** Step 6 is for a new database.

| You chose | What to check now | Which account |
|---|---|---|
| Practice data | [Open the training schedule](Practice-setup) after securing the initial account. Confirm you see fictional names. | The new installation’s initial administrator, then a practice account |
| Empty clinic | [Check the first sign-in](After-installation#at-the-browser). An empty search is expected. | The new installation’s initial administrator |
| OSCAR19 | **Stop here.** Leave the database unused. [Check the delivery and import](Migrating-from-OSCAR19#the-short-route-through-an-import) before any browser session. | The importer’s new administrator after verification |
| Restored CARLOS | Check the [receiving machine and restored file](Recovery-checkpoints). | An approved account from the restored clinic |
| Upgrade | [Compare the same records and settings](Upgrades-and-migration#verify-before-reopening). | An existing clinic account |

## Secure the first account

**6. Hand over access.** On a new installation with randomized credentials, read `sudo cat /etc/carlos-emr/initial-admin.txt` in a private terminal. Never photograph or paste these values into a ticket.

1. Sign in with the generated username, password and four-digit PIN. Keep leading zeros. Complete the required password change.
2. Create [named accounts and roles](Accounts-roles-and-access). Test a named administrator in a separate browser session before disabling `carlosdoc` and securely removing the initial credentials file.
3. Verify the server time zone, local appointment times and printed dates. Confirm [clinic settings](Clinic-configuration), named staff access and [a practice visit](Practice-clinic) in the training environment. Record package versions, province, site URL, TLS owner, backup destination, last drill and any open issue in the handover.

**Finish at a workstation.** After the initial setup, open the [illustrated workstation checks](Workstation-checks) with a named training account on the demo installation. For a new empty installation check the expected menus and settings, then complete [clinic readiness](Preparing-your-clinic).

**At the end of setup** · [Practise with fictional records](Practice-clinic) · [Prepare an empty clinic](Preparing-your-clinic) · [Rehearse a restore](Restore-rehearsal)

**Where is the file?** We verified the owner, mode and location without opening the file. The example shows `600 root root`. This is all the operator needs to include in a handover about the file’s presence.

![File metadata for the initial administrator file with no private values](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-adminloc.png)

## If a check fails

| Symptom | First action |
| --- | --- |
| Apt cannot resolve dependencies | Check [package prerequisites and versions](Download-and-verify-packages). Preserve the apt output. |
| Apt reports an interrupted configuration | Read `sudo dpkg --audit` and the first error. Correct the cause before using `sudo dpkg --configure -a` to finish pending package configuration. |
| Setup incomplete, empty schema or failed initial password replacement | Check `sudo journalctl -u mariadb -n 50`. Correct the cause, run `sudo carlos-ctl finish-install` for incomplete provisioning, then repeat step 4. Keep access closed meanwhile. |
| A different service uses ports 80 or 443 | Review the [port conflict prompt](Installer-questions#if-another-service-uses-port-80-or-443) with the service owner. |
| Browser cannot connect or shows 502 | Check DNS, the listen address and `sudo journalctl -u nginx -n 50`. Follow deployment with `sudo carlos-ctl logs -f`. |
| Sign-in rejected | Check the private file and four-digit PIN. Use [sign-in help](Signing-in-and-navigation) before trying again. |
| Missing PDF or drug lookup | Inspect `sudo journalctl -u carlos-emr-render-browser -n 50` for PDFs. For drug lookup check DrugRef version and the corresponding line of `sudo carlos-ctl check`. |

For the operator, see the [package guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md), [operator manual](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian) and [command reference](Administration-command-reference). The manual is usually under `/usr/share/doc/carlos-emr/`. Minimal systems can omit it.

[Server configuration](Server-configuration-reference) · [Server security](Server-security) · [Troubleshooting](Monitoring-and-troubleshooting) · [Future upgrades](Upgrades-and-migration)
