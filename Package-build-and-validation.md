# Build and check the Debian package set

[Home](Home) / [Developer guide](Developer-guide) / [Testing](Testing-and-quality)

[Compare package versions across a rehearsal](Upgrade-comparison) · [Check a restored database and files](Restore-rehearsal)

Use this workflow to investigate a candidate or reproduce a packaging change. For a server that will hold records, follow [installation from published assets](Installation-and-deployment) and the clinic’s review process. Local test builds are for isolated evaluation.

## Pin the inputs

Use a clean checkout and a separate Ubuntu **26.04 amd64** builder. Record the source identity and the package metadata before compiling. The committed Debian changelog can describe a development snapshot even when the application version has advanced.

```bash
git status --short
git rev-parse HEAD
dpkg --print-architecture
dpkg-parsechangelog -S Version
cat debian/carlos-ctl.pin debian/drugref.pin debian/chromium.pin debian/modsecurity.pin
```

Compare these with the [package workflow](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/.github/workflows/deb-packages.yml) and [maintainer notes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/README.source). The release job stamps the package version in its staging tree. A prerelease hyphen becomes a tilde in Debian metadata. A downloaded asset name can use a dot. Inspect **Version** inside the file when deciding upgrade order. Test the previous and proposed versions with `dpkg --compare-versions`.

| Input | Beta11 check |
| --- | --- |
| Application | Match the Maven version and [build identity](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/build-identity.md) to the intended source. Check the dependency lock. |
| DrugRef | Component 1.0.2, with the exact revision and dependency hashes specified by the packaging tree. Its Debian version tracks the EMR. |
| Administration tools | Separate `carlos-ctl` package at 1.5.2. Check the artifact against the pin. |
| Browser | Chromium and driver revision 1769342. Verify both downloads and check PDF output in the installed service. |
| Address directory | June 2026 national register. Allow about 10 GiB extra work space for download, sort and packing. A verified local archive can be supplied through `CARLOS_NAR_ZIP`. |
| ModSecurity | Keep the runtime and development packages at the same build. Check the backport pin and whether Ubuntu already supplies a compatible pair. |

## Build on the disposable builder

1. Install the build dependencies in the pinned workflow, including JDK 25, Maven, debhelper and the Tomcat build inputs. Check them with `dpkg-checkbuilddeps`. Keep this environment separate from the install test. The target server uses the private CARLOS service.
2. From the prepared staging tree run `dpkg-buildpackage -us -uc -b`. Inspect the resulting `.changes` file in the parent directory. A source build checks dependency locks. If you supply prebuilt WARs, verify their identity, dependencies and provenance at the build that produced them.
3. Prepare the pinned CLI using the [CLI fetch step](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/fetch-carlos-ctl.sh). When the matching backport is needed, use [the backport build](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/build-modsecurity.sh) with the additional workflow dependencies.
4. Inventory only this run’s files in a clean directory. Keep the digests, source revision and build log together. A locally generated checksum supports later comparison. It provides no publisher attestation.

```bash
for deb in ./*.deb; do
  dpkg-deb -f "$deb" Package Version Architecture
  sha256sum "$deb"
done
```

## Why did the installer skip the email question?

Start at the [certificate screens](Installer-questions#certificate-and-email). This test used the local **2026.08.0~beta11+wikidemo1** candidate. The alternate menu selections were replayed from the package's debconf templates in an isolated environment. No certificate was requested.

![Five local package versions for this check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installation-and-deployment-deblist.png)

### Compare the submitted package with the checkout

On a disposable builder, choose **one** application DEB and extract its control files into a new private directory. This reads the package without installing it.

```bash
control=$(mktemp -d)
dpkg-deb --control "$deb" "$control"
grep '^Template:' "$control/templates"
cmp "$control/templates" debian/carlos-emr.templates
cmp "$control/config" debian/carlos-emr.config
```

Set `deb` to the verified application package path before running the block from the source root. Our capture used `/run/wiki-control` on a clean container. The package contains twelve templates.

![Template names extracted from the built application DEB](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-package-build-and-validation-templist.png)

![Both packaged control files matching their source files byte for byte](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-package-build-and-validation-tempdiff.png)

### Read the condition, then test both paths

[The configuration script](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.config) reads `carlos-emr/tls-mode`. It asks for `carlos-emr/acme-email` only when that value is `acme`. Look at the surrounding branch as well as the [template text](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.templates).

![Configuration branch around the conditional email prompt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-package-build-and-validation-tempacme.png)

![ACME selected in the package's TLS question](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-05b-tls-acme.png)

![The email question on the ACME path](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-email.png)

For a repeatable review, compare the self-signed, ACME and manual selections in separate clean configurations. Expect the email field only on the ACME path. Confirm that the next common question still appears on the other two paths.

### Check the notices too

Four of the prompts are associated with installation events in [postinst](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/debian/carlos-emr.postinst). They won't all appear in one successful installation.

![Four post-installation debconf calls in the package](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-package-build-and-validation-templpost.png)

Use the [full image index](Installer-questions) to compare each condition. Keep replays labelled, use a fictional address and leave actual initial sign-in details off screen.

## Test on a second machine or container

Follow the [package validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md). Choose a fresh systemd environment for each billing province. Confirm external delivery and live integrations are disconnected. Use a fictional dataset only on the disposable target. Apply the verified set together.

Run `sudo carlos-ctl check`. Compare installed versions with the package inventory and **About**. Exercise first sign-in, a scheduled visit, an unsigned note, drug search, a PDF, a result and a task. Confirm selected tests actually ran and check for application restarts. Run a [backup drill](Backups-and-recovery), then separately test upgrade, migration and recovery where the change affects them.

For documentation, record exactly what was built and where behaviour differed. For publication, follow the [release process](Release-and-maintenance-process) and its required evidence. [This manual’s beta11 checks](Validation-record) illustrate the narrower scope of a documentation run.

## When the release appears

Use [the published package checks](Download-and-verify-packages) and compare the tag with [the candidate source](Validation-record). Record the exact revisions, provenance, package headers and any changes to installer wording. The candidate’s one-address index can only show that lookup works for that example.

| Isolated Ubuntu 26.04 amd64 host | What to repeat with the official set |
|---|---|
| New Ontario and BC installs | Check the province, prompts, service status, first password change, fresh login and the expected empty or practice search. |
| Ontario and BC beta 10 upgrades | Keep the original package list and a tested recovery set. Compare the [before and after samples](Upgrade-comparison), including a file read from the chart and a new sign-in. |
| Both provinces with the complete index | Look up known public addresses from different regions and an invented address that should return no match. Compare the selected street, city, province and postal code. Check a record after reopening. |

Record each result separately. Retain the local build labels on candidate screenshots. Replace an illustration only when the control or result differs. If an asset is missing or its origin cannot be verified, keep the release check open.
