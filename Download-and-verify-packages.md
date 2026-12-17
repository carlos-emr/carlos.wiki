# Download and verify the Debian packages

[Home](Home) / [Running CARLOS](System-administration) / [New installation](Installation-and-deployment) or [Upgrade](Upgrades-and-migration)

Use these checks on the destination server **before** installing anything. A successful simulation leaves the installed software unchanged. For older installations read [upgrade exceptions](Upgrade-compatibility) first.

**Can I install beta 11 from GitHub?** Check [CARLOS releases](https://github.com/carlos-emr/carlos/releases) for the complete application set and [carlos-ctl releases](https://github.com/carlos-emr/carlos-ctl/releases) for the matching tool. The latest published pair we found was **beta 10** and **1.5.1**. The [beta 11 candidate](Validation-record) pictured here uses **1.5.2** and locally built application packages ending in `+wikidemo1`. If the required files or their verification evidence are missing, stop before changing the server.

## 1. Collect one release

Open [CARLOS releases](https://github.com/carlos-emr/carlos/releases) and find **2026.08.0-beta11**. If only source archives, a tag or a partial upload are visible, wait for publication. Keep the working directory private and separate from earlier releases. Use a new directory in your Bash session.

```bash
mkdir -m 700 "$HOME/carlos-beta11" && cd "$HOME/carlos-beta11"
pwd
```

If that directory already exists, choose a new empty one. Confirm the path printed by `pwd` before downloading. Download or transfer each `.deb` and its adjacent `.deb.sha256` to it. Skip the WAR, source archives and container images. If GitHub CLI is already set up, this is an alternative to selecting the files by hand.

```bash
gh release download 2026.08.0-beta11 --repo carlos-emr/carlos \
  --pattern '*.deb' --pattern '*.deb.sha256'
```

| Package | Expected for this candidate |
| --- | --- |
| `carlos-emr` | `amd64`, Debian version `2026.08.0~beta11`. Includes the PDF browser and address index. |
| `carlos-emr-drugref` | `all`, **exactly the EMR version**. Supplies local drug lookup. |
| `carlos-ctl` | `all`, pinned to `1.5.2`. Include it even if already installed. |
| `libmodsecurity3t64` and `libmodsecurity-dev` | Both `amd64`, same version. The candidate backport is `3.0.17-1~carlos26.04.1`. |

Check installed libraries with `dpkg-query -W libmodsecurity3t64 libmodsecurity-dev`. A fresh machine may report both missing. Keep both supplied packages together unless a **newer fixed pair** is already installed. In that case move **both** backports and both checksums out of this folder. Stop for mismatched versions. See [package dependencies](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md) if the release inventory differs.

## 2. Check contents and integrity

Run the block from the new directory. It checks each actual file against its companion digest. This handles GitHub's use of dots in asset names where Debian versions contain a tilde.

```bash
(
  set -eu
  for deb in ./*.deb; do
    test -f "$deb" && test -s "$deb.sha256" || {
      echo "Missing package or checksum for $deb" >&2
      exit 1
    }
    read -r digest _ < "$deb.sha256"
    printf '%s  %s\n' "$digest" "$deb" | sha256sum --check --strict
    dpkg-deb -f "$deb" Package Version Architecture
  done
)
```

**Stop on any error.** Count the packages against the table. The loop cannot detect a wholly missing package and its missing checksum. Make sure there are no unrelated files ending in `.deb`. Expect one `OK` per package and review all three metadata fields. Discard suspect downloads and obtain a fresh copy from the official release.

![Five local Debian files pass SHA-256 verification](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/verify-files.png)

*The rehearsal used locally generated checksums. The examples separate the two checks so their output is easier to read.*

![Package, version and architecture from five dpkg-deb headers](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/versions.png)

*The +wikidemo1 suffix identifies the documentation build. Expect the published release version on downloaded packages.*

A checksum protects against a damaged transfer. Check build provenance independently with a recent GitHub CLI. The CLI package comes from a separate project. Verify the other packages against CARLOS.

```bash
(
  set -e
  for deb in ./*.deb; do
    repo=carlos-emr/carlos
    case "$deb" in
      ./carlos-ctl_*) repo=carlos-emr/carlos-ctl ;;
    esac
    gh attestation verify "$deb" --repo "$repo"
  done
)
```

Resolve any missing or failed verification before use. This step applies to the published assets. The [local test build](Validation-record) has no release attestations.

## 3. Preview the transaction

```bash
sudo apt update
sudo apt-get -s install --no-remove ./*.deb
```

Check each proposed package, version and architecture. On a fresh server many dependencies will be added. On an upgrade expect the existing companion packages to remain. **Stop for removals, downgrades or unresolved dependencies.** Only the [early standalone renderer](Upgrade-compatibility#older-package-layouts) needs a specific removal review. If DrugRef was intentionally left out, follow [the exception for that installation](Upgrade-compatibility#older-package-layouts).

![Apt simulation lists the three CARLOS packages and two ModSecurity packages with five upgrades and zero removals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/simulate.png)

*Our beta10 upgrade example. The Inst and Conf lines are proposed actions. No packages changed during this step.*

Keep this terminal in the verified directory. If the files or installed packages change, repeat the checks.

**Next** · [Install on an empty server](Installation-and-deployment#install-the-packages-together) · [Take the final pre-upgrade backup](Upgrades-and-migration#freeze-writes-and-back-up)
