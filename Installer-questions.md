# Answer the CARLOS installer questions

[Home](Home) / [Install CARLOS](Installation-and-deployment#install-the-packages-together) / Interactive setup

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

## If another service uses port 80 or 443

An extra question can list services that would have to stop. The default is **No**. Accepting can stop them now and disable or mask them at boot. Review the list with the service owner. If you decline, resolve the conflict separately and run `sudo carlos-ctl finish-install` to complete a pending installation. Check the recorded decision in `/var/log/apt/term.log` or `sudo journalctl -t carlos-emr`.

When a successful install shows the final administrator notice, record only the location of the private file. No screenshot of credentials is needed.

The [package reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) explains the retained `stop-port-conflicts` setting for automated installations.

[Return to step 4 and check the running system](Installation-and-deployment#check-the-running-system) · [Installer definitions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.templates)
