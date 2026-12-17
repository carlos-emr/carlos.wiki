# Answer the CARLOS installer questions

[Home](Home) / [Install CARLOS](Installation-and-deployment#install-the-packages-together) / Interactive setup

**[Open the illustrated index (PDF)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/CARLOS-DEB-installer.pdf)** · [Download the 16 pictures, transcripts and offline guide (ZIP)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/CARLOS-DEB-screenshots.zip)

**Which screen are you on?** The CARLOS package has eight setup questions, including one for ACME only. Four other dialogs can appear while the package is being configured. You won’t see every picture in a single installation.

[Port conflict](#if-another-service-uses-port-80-or-443) · [Administrator notice](#where-are-the-first-sign-in-details) · [Service stopped](#which-service-was-stopped) · [Incomplete installation](#why-is-carlos-still-unavailable)

Screens 1–8 came from the English Ubuntu 26.04 package setup in a disposable container. The alternate selections show the same menus with a different row highlighted. We replayed screens 9–12 with the package’s own debconf templates and sample service names and outcomes. Ubuntu and apt may ask additional questions.

Keep this page beside the terminal while apt runs. In the text installer, type a value or use the arrow keys, press **Tab** to move to a button, then **Enter** to confirm. Existing settings, preselected answers and the terminal frontend can change which screens appear.

**Decide first** · [Network](#host-name-and-address) · [Billing](#billing-province) · [Memory](#java-heap) · [HTTPS](#certificate-and-email) · [Administrator](#initial-administrator) · [Training data](#demonstration-data)

| Before starting | Have ready |
| --- | --- |
| Network | Full DNS name, intended listener and the certificate plan |
| Database | Province and whether this is a disposable demo |
| Handover | Who can collect the private first-login details and check the workstation |

**The two choices to double-check** are [billing province](#billing-province) and [demonstration data](#demonstration-data). Leave demonstration data off for an empty clinic or an import target.

## Host name and address

**1. Host name.** Enter the full DNS name staff will use, without `https://`, a port or a path. Check it resolves from a workstation. This becomes the nginx site name and the certificate name. `localhost` is suitable only on the same machine. Use the site name for remote access.

![CARLOS installer requesting the host name clinicians will use](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-hostname.png)

*The .example address is reserved for illustration. Substitute the name assigned to your server.*

**2. Listen address.** This is an IP address on the server. Use `127.0.0.1` to keep a rehearsal local. Use an assigned interface address for the intended network. `0.0.0.0` listens on every IPv4 interface, so review network access first. This choice controls nginx. The application and database stay on loopback.

![Listen address dialog explaining the difference between all interfaces and local access](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-bind.png)

*If the server is reachable only from its own console, check this answer and the permitted network route.*

## Billing province

**3. Confirm with the billing lead.** This answer determines the database schema at creation. There is no in-place province switch. An OSCAR19 import needs a compatible empty target.

| Answer | Result |
| --- | --- |
| `on` | Ontario schema and Ontario billing |
| `bc` | British Columbia schema and BC billing |
| `other` | Ontario schema and billing defaults for provinces without native support. Confirm local billing arrangements separately. |

![Billing province selection with Ontario, BC and other choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-province.png)

**3b · British Columbia.** The red row shows the current selection. If you’re migrating a BC database, check that `bc` is highlighted before continuing.

![Billing province menu with bc highlighted](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-03b-province-bc.png)

**3c · Other.** This selection uses the Ontario database layout. Check the local billing arrangements before going further.

![Billing province menu with other highlighted below on and bc](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-03c-province-other.png)

## Java heap

**4. Start with the offered size** on a dedicated machine. The installer suggests half the detected RAM between `2g` and `8g`. For example, a dedicated 8 GB machine typically offers `4g`. Allow memory for MariaDB, the OS and rendering. Record any override and review [capacity](Performance-and-capacity) after testing.

![Java heap question with a value calculated from the example machine's RAM](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-heap.png)

*The suggestion on your machine may differ.*

## Certificate and email

**5. Choose how staff browsers will trust the server.** HTTPS is enabled from the start.

![TLS mode menu offering selfsigned, acme and manual](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-tls.png)

| Mode | What to have ready | What to verify |
| --- | --- | --- |
| `selfsigned` | An isolated setup or an approved local trust plan | Browsers warn until trust is established. Replace the temporary certificate before routine use. |
| `acme` | Public DNS pointing to this host, inbound TCP 80 and a monitored contact address | Successful issuance and renewal. Keep the challenge path reachable. |
| `manual` | A site-issued certificate chain and protected key | Place `fullchain.pem` and `privkey.pem` under `/etc/carlos-emr/tls/`, then run `sudo carlos-ctl cert manual`. The temporary certificate remains until the replacement is adopted. |

**5b · ACME.** This selection opens the email question next. It needs public DNS and a reachable challenge endpoint before a certificate can be issued.

![TLS menu with acme selected in the middle](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-05b-tls-acme.png)

**5c · Manual.** The next question is about the administrator. The temporary certificate stays in place until you install your own.

![TLS certificate menu with manual selected at the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-05c-tls-manual.png)

**6. ACME email.** This question appears only for `acme`. A blank answer defers the request. Once public DNS and port 80 are ready, use `sudo carlos-ctl cert acme admin@clinic.example` with the actual contact address.

![Let's Encrypt registration email field with an option to defer the request](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-email.png)

*Use a mailbox the certificate owner monitors.*

After apt finishes, run `sudo carlos-ctl cert status`. Check mode, name and validity dates, then test in a workstation browser. In manual mode arrange renewal with the issuer. The scheduled job flags a certificate nearing expiry.

![Certificate status reports selfsigned and localhost on an isolated rehearsal machine](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tlscheck.png)

*This is a local rehearsal. A clinic workstation should see a trusted certificate for its site name.*

## Initial administrator

**7. Choose Yes.** The installer replaces the shared starting credentials with random ones and saves them in the root-only `/etc/carlos-emr/initial-admin.txt`. Keep this file private. Never include it in screenshots or support requests.

![Installer asking whether to randomize the seeded administrator credentials](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-seed.png)

*This screen contains the question only. Do not capture the generated credentials.*

## Demonstration data

**8. Choose No** for every clinic and migration target. Choose **Yes** only on a disposable, isolated training system. Demonstration data includes publicly known development logins and fictional records. In BC it replaces the seeded specialist directory. Removing the dataset requires rebuilding the database.

![Demonstration data warning with the choice to decline the fictitious dataset](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-demo.png)

*If you loaded examples accidentally, stop before adding any real information. Start with a clean target.*

**That was the last setup question.** If the installer finished, [check the services and backups](Installation-and-deployment#check-the-running-system). Then [choose the right first account](Installation-and-deployment#ready-for-the-first-browser-session). If you see another dialog, match its heading below before continuing.

## If another service uses port 80 or 443

**9 · Port conflict.** Read the service list before answering. This example names Apache. **No** is highlighted.

![Example port conflict with apache2.service and No selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-09-stop-port-conflicts.png)

An extra question can list services that would have to stop. The default is **No**. Accepting can stop them now and disable or mask them at boot. Review the list with the service owner. If you decline, resolve the conflict separately and run `sudo carlos-ctl finish-install` to complete a pending installation. Check the recorded decision in `/var/log/apt/term.log` or `sudo journalctl -t carlos-emr`.

## Where are the first sign-in details?

**10 · Administrator notice.** The package can display this notice after you choose to replace the initial password and the private file exists. It gives the file location. Keep its contents out of screenshots and support requests.

![Administrator notice giving the protected file location and the deployment check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-10-initial-credentials.png)

**Moving from OSCAR19?** Pause here. Complete the [import into an unused target](Migrating-from-OSCAR19) before the first sign-in. A file notice alone doesn’t establish that all services started.

## Which service was stopped?

**11 · Service change.** This is the other outcome of the port decision. If a listed service was stopped, CARLOS reports its name, what changed and how the service owner can bring it back after moving it to another port. The example shows a disabled service. Check the actual message on your host.

![Example notice naming the service and showing that it was disabled](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-11-stopped-port-conflicts.png)

## Why is CARLOS still unavailable?

**12 · Installation incomplete.** Start at **What failed**. Here the database was unavailable during configuration. The message on your server may name another step.

![Installation incomplete dialog with MariaDB availability shown as the sample cause](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-12-install-incomplete.png)

Keep the existing data. After the cause is corrected, run `sudo carlos-ctl finish-install` and then `sudo carlos-ctl check`. Review the [failed checks](Installation-and-deployment#if-a-check-fails) and any separate DrugRef messages. An apt completion message alone does not tell you whether the application is ready.

The [package reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) explains the retained `stop-port-conflicts` setting for automated installations.

[Return to step 4 and check the running system](Installation-and-deployment#check-the-running-system) · [Installer definitions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.templates)
