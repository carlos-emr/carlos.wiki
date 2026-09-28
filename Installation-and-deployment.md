# Installation and deployment

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

A fresh installation has two parts: putting the right packages on a prepared host and proving that the clinic can use the result. Work with the clinic before starting so you know the site name, whether this is a new clinic or a migration, and who will hold the initial credentials. Keep the maintained package guide open while you work; it contains the release-specific prompts that matter at the terminal.

## Before installing

Use a dedicated Ubuntu 26.04 LTS amd64 server or VM. Confirm DNS, storage, `universe`, access to the release assets, and an operator who can use `sudo`. Agree with the clinic whether this is a fresh installation or a migration. Take a VM snapshot before changing a prepared host. Download the matching `carlos-emr` package and `.sha256` file from the [2026.08 release assets](https://github.com/carlos-emr/carlos/releases); add the matching DrugRef package if the clinic prescribes. The eForm renderer is included in the main package for current 2026.08 builds.

## Install the matching packages

From the directory containing the downloaded files, verify each checksum with `sha256sum -c <matching-file>.sha256`. Read the result before continuing. Install all packages selected for the site in one `sudo apt install --no-remove ./<package>.deb ...` command. Replace the angle-bracketed filenames with the exact downloaded names. `--no-remove` stops apt if it would remove a companion package. The installer asks for site settings; record the choices and keep generated credentials protected.

> **SCREENSHOT NEEDED — OP-INSTALL-PROMPTS:** Show a synthetic installer prompt for the site hostname and certificate choice. Hide passwords, real addresses, and certificate keys.

The maintained [package installation guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/install-deb.md) gives the exact asset naming, installer questions, and version-specific upgrade exceptions. Follow it beside this guide. Do not invent a package version from the release-train name.

## Prove the installation

Run `sudo carlos-ctl check` on the server and inspect every failed item. Check `sudo systemctl status carlos-emr-render-browser` and the renderer startup result in the application logs. Read the initial administrator credential from `/etc/carlos-emr/initial-admin.txt` using `sudo`, sign in, complete the forced password reset, create named staff accounts, disable the seeded account, and remove the credential file. Set up an off-host backup repository and test a full backup and verification before clinic use.

> **SCREENSHOT NEEDED — OP-INSTALL-CHECK:** Show a successful redacted `sudo carlos-ctl check` result and the application sign-in page for the same synthetic installation.

If package setup stops, collect the exact error and use the troubleshooting section of the maintained installation guide. A command returning successfully does not replace checking CARLOS from the browser and with a representative clinic workflow.

The installation is ready for handover when the health check passes, the first administrator account is secured, backups are verified, and a clinic representative can complete a small fictional workflow in the browser. Record the package versions, host name, backup location, and any choices made during setup for the person who will maintain it next.

## Related pages

[Server security](Server-security) · [Clinic configuration](Clinic-configuration)

[Requirements and compatibility](Requirements-and-compatibility) · [Prepare your clinic for CARLOS](Preparing-your-clinic)
