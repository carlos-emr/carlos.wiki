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

## Test on a second machine or container

Follow the [package validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md). Choose a fresh systemd environment for each billing province. Confirm external delivery and live integrations are disconnected. Use a fictional dataset only on the disposable target. Apply the verified set together.

Run `sudo carlos-ctl check`. Compare installed versions with the package inventory and **About**. Exercise first sign-in, a scheduled visit, an unsigned note, drug search, a PDF, a result and a task. Confirm selected tests actually ran and check for application restarts. Run a [backup drill](Backups-and-recovery), then separately test upgrade, migration and recovery where the change affects them.

For documentation, record exactly what was built and where behaviour differed. For publication, follow the [release process](Release-and-maintenance-process) and its required evidence. [This manual’s beta11 checks](Validation-record) illustrate the narrower scope of a documentation run.
