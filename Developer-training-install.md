# Reproduce the three training installations

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

The login tour, the populated Ontario list and the BC results came from separate database states. To repeat an observation, start with the state the guide describes. Use disposable instances with fictional data and no outbound deliveries.

## Record the source and packages

For this check the source was [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a). The candidate was still ahead of the beta 10 tag. A build label in the UI doesn’t establish which release artifacts were used.

![Source revision, nearest tag and empty local beta 11 tag listing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-devpin.png)

[Build the package set](Package-build-and-validation) in the isolated Ubuntu 26.04 amd64 environment. Retain the build log and package hashes privately. Compare the **Version** fields with the expected local build. The control utility has separate versioning.

![Version and architecture fields of the application and DrugRef packages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-devbinary.png)

![The three installed versions in the BC test container](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-boxbcbuild.png)

## Choose a starting state

| Instance | Prepare | Verify |
|---|---|---|
| New installation | Ontario, demonstration data off, initial administrator handover enabled | First password change, fresh sign-in, empty search, logout |
| Ontario practice | Demo data and the fictional pair, with saved history, forms and attachments where required | Search by number, compare a filed copy, check the [two-row CSV](Demo-template-search) |
| BC practice | BC migrations, demo data and the pair registered locally | Different IDs, the same report headings and the BC billing menu |
| Migration rehearsal | A fourth, unused receiver | [Import checks before browser access](Demo-migration-check) |

Use the [package validation runbook](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/ui-tests/deb-install-validation.md) and [project runner](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/deb-docker-validation.sh). The runbook includes environment preparation, the first password change and fixture requirements. A fixture-dependent test can fail against an otherwise healthy empty system. See [the recorded example](Validation-record#sign-in-and-walkthrough-review).

## Check three identities before testing

Compare **About**, the deployed application metadata and the installed package. The suffix in these screenshots identifies a documentation build. Don’t substitute it for the name of a published package.

![About reports the build tag including the documentation package job](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-supportbuild.png)

![Application build version and Debian package version on the Ontario example](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-boxonabout.png)

![Application build version and package on the BC example](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-developer-training-install-boxbcabout.png)

Record the province and fixture state with the role, browser and selected workflow. Generate a new practice record when the test needs to change persisted data. Don’t assume an ID copied from another host resolves to the same record.

## Keep the result repeatable

Run [the targeted browser checks](Developer-screen-tests). If a test adds rows, repeat it against a fresh or reset fixture as needed. Retain only synthetic sample files. Recheck a saved output after reopening the relevant UI and match a file by content as well as name. For a fresh installation, capture the blank password prompt **before** entering private information. Stop capture before filling the form.

[Build and check the Debian package set](Package-build-and-validation) · [Development environment](Development-environment) · [What was checked for beta11](Validation-record)
