# Install CARLOS on an Ubuntu server

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

The Debian packages are the server installation described in the [CARLOS README](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/README.md). They install the application, MariaDB, an nginx front door with a web application firewall, HTTPS, scheduled backups, the eForm PDF renderer, and the `carlos-ctl` administration command on one Ubuntu machine. This guide follows a new, empty installation. If you are moving an OSCAR19 clinic, prepare the target with this guide, then follow [Migrate from OSCAR19](Migrating-from-OSCAR19) before first sign-in or adding clinic data. The importer requires an unused target with no demonstration data. For other transfers, see [Data import and export](Data-import-and-export).

Keep the release's [package installation guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) beside this page. It has the exact asset names, installer dialogs, and release-specific exceptions. The [developer container](Development-environment) and the Podman deployment mentioned in the README have different setup instructions. Commands below run in a terminal **on the new server** unless a step says otherwise.

On this page: [prepare the host](#before-you-download) · [check the downloads](#download-and-check-one-release) · [install](#install-the-packages-together) · [verify](#check-the-running-system) · [first sign-in](#secure-the-first-account) · [backups and TLS](#set-up-backups-and-the-certificate) · [resolve a failure](#if-a-check-fails)

> **Pre-production** — Use an isolated evaluation host with fictional data. Before using any patient information, complete local technical, privacy, security, regulatory and recovery reviews.

## Before you download

Use a dedicated Ubuntu 26.04 LTS server or VM with an amd64 (x86-64) processor, an account allowed to run `sudo`, and enough space for the database, documents, and backups. [Requirements and compatibility](Requirements-and-compatibility) explains the sizing and network checks. Record the name staff will use to reach CARLOS, how they will reach it over HTTPS, whether the server is for evaluation or clinic use, and the billing province. **The billing province selects the database structure at first install and cannot be changed in place later.**

Check the basics on the intended host:

```bash
cat /etc/os-release
dpkg --print-architecture
free -h
df -h /var
sudo ss -ltnp '( sport = :80 or sport = :443 )'
```

Confirm that the output shows Ubuntu 26.04 and `amd64`, and that memory and free space meet the [starting requirements](Requirements-and-compatibility). Check that the Ubuntu `universe` component is enabled and package lists are current. The packaged Tomcat libraries and ModSecurity dependencies come from `universe`; the separate Ubuntu `tomcat11` **service** package is not part of this installation. CARLOS starts its own private Tomcat service, and the packages refuse to install alongside `tomcat11` rather than expose a second web server.

Arrange DNS and firewall access before installation. Staff need HTTPS on port 443, while the operator needs SSH access. A Let's Encrypt certificate needs a public DNS name and inbound port 80 during issuance and renewal. A self-signed certificate is available from the start if those are not ready. If users will connect from outside the practice network, use the server's DNS name rather than a public IP address; the packaged web application firewall expects that host name. Take a VM snapshot before installing on a prepared host.

## Download and check one release

Choose the exact build on the [CARLOS releases page](https://github.com/carlos-emr/carlos/releases). Wait for a complete published asset set. Download the packages and their matching `.sha256` files to a **new, empty directory**. A tag alone supplies no installable package.

| Component | What to check for beta 11 |
| --- | --- |
| `carlos-emr` | amd64, includes the eForm browser and a read-only Canadian address index in `/usr/share/carlos-emr/addresses.zip`. No separate geocoder is required. |
| `carlos-emr-drugref` | The Debian version matches the EMR. The underlying DrugRef release is 1.0.2. |
| `carlos-ctl` | Independently versioned administration tools. The candidate pins 1.5.2. |
| `libmodsecurity3t64` and `libmodsecurity-dev` | Matching amd64 pair. This build needs the runtime library at 3.0.17 or later. The nginx connector also needs the matching development package. |

Check `apt-cache policy libmodsecurity3t64 libmodsecurity-dev tomcat11-common libtomcat11-java`. If a newer fixed Ubuntu pair is already installed, move **both** backports and their checksums out of the working directory. Otherwise include both supplied backports in the same transaction. The Tomcat libraries need at least `11.0.27~us1-0ubuntu1~26.04.1`. Resolve missing candidates or unexpected downgrades before proceeding.

## Install the packages together

From that directory run this Bash block. It reads each digest against the actual local filename and stops on a failed check. Inspect the inventory first. A checksum cannot prove who published an asset. For release provenance, use `gh attestation verify` against `carlos-emr/carlos-ctl` for the CLI and `carlos-emr/carlos` for the EMR and companion packages.

```bash
(
  set -eu
  for deb in ./*.deb; do
    test -f "$deb"
    read -r digest _ < "$deb.sha256"
    printf '%s  %s\n' "$digest" "$deb" | sha256sum --check --strict
    dpkg-deb -f "$deb" Package Version Architecture
  done
  sudo apt update
  sudo apt install --no-remove ./*.deb
)
```

Review the proposed transaction before accepting. Stop if the expected packages are missing or apt proposes a removal. The packaged Tomcat runs privately behind nginx. The separate Ubuntu `tomcat11` service conflicts with this setup.

The installer asks for these settings. Pause at each prompt and check it against the site's recorded choices:

| Installer question | What the answer changes |
| --- | --- |
| Host name | nginx's site name and the certificate subject. Use the name staff will enter in the browser. |
| Listen address | `0.0.0.0` accepts connections on the server's interfaces; `127.0.0.1` is for local staging or a separate proxy. |
| Billing province | `on` and `bc` install different schemas. `other` currently installs Ontario schema and billing settings. This choice cannot be changed in a populated database. |
| Java heap | The installer suggests half of physical RAM, from `2g` to `8g`, on a fresh install. The database and operating system need memory too. |
| TLS mode | Self-signed works immediately with a browser warning; ACME (Let's Encrypt) needs public DNS and port 80; manual mode uses a certificate and key supplied by the operator. |
| Let's Encrypt email | Asked only for ACME. An empty answer skips requesting a certificate at install time. |
| Replace seeded administrator password | Accept the default **yes** for a clinic installation. The replacement credentials go into a root-only file for the first sign-in. |
| Load fictitious demonstration data | Leave the default **no** for a clinic system. The fake dataset is for an empty evaluation or development database and cannot be removed without destroying that database. |
| Other services on ports 80 and 443 | A conditional prompt can stop a conflicting managed service. A non-interactive install can proceed without asking. Move unrelated workloads first. Containers and manually launched programs may continue to hold the ports. |
| Completion | With administrator replacement enabled, protect the displayed one-time credentials. Keep installation transcripts private. |

![The installer asks which billing province to use, with Ontario, BC and other choices](https://raw.githubusercontent.com/carlos-emr/carlos/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/images/install/03-province.png)

The installer then sets up the service accounts, database, configuration, certificate, and running services. The web application can take about two minutes to deploy. Apt may print a notice that a local `.deb` was read “unsandboxed as root” because `_apt` could not enter your download directory; the [package guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#install) explains that notice. A successful apt exit is only the end of package installation, not the final application check.

## Check the running system

Run the package's health check first:

```bash
sudo carlos-ctl check
sudo systemctl status carlos-emr-render-browser
sudo carlos-ctl logs -n 200
```

Read every failed probe in `check`. It tests the application and supporting services, schema, network exposure, certificate, web application firewall, and DrugRef if installed. An initial backup-freshness warning needs another check after you set up and run the first backup below. The eForm render browser needs its **own** service check: it turns saved eForms into PDFs and has a separate journal. In the application log, look for `eForm browser renderer startup check passed.` Press `q` to leave the service-status display. If the server was just restarted, allow the web application time to deploy before treating an early 502 response as a permanent failure.

Open `https://<your-host>/` from a staff-accessible browser. Confirm the sign-in page loads through HTTPS and that the browser reaches the intended host name. A browser warning is expected for the initial self-signed certificate; replace it with a certificate trusted by the clinic's browsers before routine use. A command-line health check cannot prove that staff can sign in or use the application.

## Secure the first account

**Migrating from OSCAR19?** Complete backup setup below, then follow [Migrate from OSCAR19](Migrating-from-OSCAR19) before signing in. The importer creates a separate emergency administrator and removes the seeded `carlosdoc` account. The first-account steps in this section apply to a new clinic starting with an empty database.

If the installer replaced the seeded administrator password, read the generated credentials on the server with `sudo cat /etc/carlos-emr/initial-admin.txt`. Keep the terminal private and do not copy those credentials into a ticket or screenshot. Sign in as the seeded administrator, complete its forced password reset, create named administrator and staff accounts, then disable the seeded account and remove the one-time credentials file. [Accounts, roles, and access](Accounts-roles-and-access) covers the application settings.

## Set up backups and the certificate

The default restic repository—the place encrypted backups are written—is on the server. It is useful as a local first tier, but it cannot recover the clinic if that machine and its storage are lost. Point `RESTIC_REPOSITORY` in the protected `/etc/carlos-emr/backup.env` to a different machine or storage service, keep a separate copy of `RESTIC_PASSWORD` away from the server, and configure a backup-failure alert. The application encryption key also needs a separate protected copy; [Backups and recovery](Backups-and-recovery) names its file and explains why it matters. Then run:

```bash
sudo carlos-ctl backup full
sudo carlos-ctl backup verify
sudo carlos-ctl backup status
```

`backup verify` restores the newest database dump into a scratch database; it does not replace a rehearsal of the full recovery procedure. Run `sudo carlos-ctl check` again after this setup and investigate any remaining backup warning. [Backups and recovery](Backups-and-recovery) explains what to keep and what to test. If the site will use Let's Encrypt and its public DNS and port 80 are ready, `sudo carlos-ctl cert acme <email>` can request a trusted certificate. Otherwise arrange a trusted manual certificate or record how browser trust will be managed. Check the result with `sudo carlos-ctl cert status` and a real browser connection.

## If a check fails

Do not retry the whole installation blindly. Keep the exact error and time, then use the failed check to choose the next place to look:

| What you see | First check |
| --- | --- |
| Apt returned, but `check` says provisioning never finished or the database has no tables | Run `sudo carlos-ctl finish-install` and read its result; check `journalctl -u mariadb` if the database step failed. |
| Application stopped after a seeded-password replacement failure | The package keeps it disabled rather than expose the known password. Read the install log and use `sudo carlos-ctl finish-install` after correcting the cause. |
| Browser cannot connect | Check `sudo journalctl -u nginx -n 50` and confirm the listen address and firewall route. |
| 502 just after installation | Follow `sudo carlos-ctl logs -f` while the web application deploys. |
| Generated administrator credentials are rejected | Read the root-only credentials file again rather than using a development password. The PIN must be exactly four digits. |
| eForm PDF fails but application logs show little | Check `sudo journalctl -u carlos-emr-render-browser -n 50`. |
| Drug search is empty | Check whether the matching DrugRef package was installed, then read the DrugRef probe in `sudo carlos-ctl check`. |
| A page fails without an application error | Check `sudo carlos-ctl waf tail` for a blocked request. |

The [package troubleshooting table](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#troubleshooting) has the longer diagnostic paths. For an installation that is already serving a clinic, coordinate interruptions and recovery through [Monitoring and troubleshooting](Monitoring-and-troubleshooting).

## Hand over the installation

Record the exact installed package versions, site name, billing province, certificate method, backup destination and verification result, administrator handoff, and any checks still open. Show the clinic contact how to find help and have an authorized person confirm sign-in and an appropriate task in the intended environment. Use fictional records only in an evaluation or test installation. The installed operator manual at `/usr/share/doc/carlos-emr/README.Debian`, also [available in the source](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.README.Debian), `man carlos-ctl`, and the [administration command reference](Administration-command-reference) are the next references for whoever maintains the server.

See [what was tested](Validation-record) for differences between the isolated documentation build and a published package. Developers can follow [package build and validation](Package-build-and-validation).

## Related pages

[Requirements and compatibility](Requirements-and-compatibility) · [Backups and recovery](Backups-and-recovery) · [Server security](Server-security) · [Server configuration reference](Server-configuration-reference)
