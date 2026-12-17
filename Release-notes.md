# What to check in CARLOS 2026.08.0-beta11

[Home](Home) / [Contents](Contents)

Open **About** while signed in. Record the full build string, including its job and build number when shown. Compare it with the [release listing](https://github.com/carlos-emr/carlos/releases) and the package versions recorded by your operator. These notes describe the beta 11 candidate at [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a). Use the release assets only after the tag and matching packages are published.

## Changes to demonstrate to staff

| Area | Practical check with fictional data |
| --- | --- |
| Registration | Look up a mailing address, check the unit, save it and reopen the Master Record. Recheck phone extensions after conversion. |
| Schedule and chart | Verify patient details at both ends of an appointment move. In a second window, check the prompt before taking over an existing note. |
| Prescribing | Review no-substitution instructions on renewal. Look for a service-unavailable message during interaction checking. An incomplete check provides no reassurance. |
| Preventive care | Compare a refused dose, an ineligible entry and a completed dose. Check the recorded follow-up date and make sure missing measurements remain distinguishable from in-range results. |
| Incoming reports | Compare the original and corrected report, comments and flags. Check the receipt for the selected report after forwarding. |
| Consultations | Look for earlier requests even when their service has been retired. Review the attachment list on each new referral. |
| Ontario billing | Recheck invoice balances. Look for the matching Ministry confirmation after a file submission. |
| BC billing | Include a negative payment and claims with whole-dollar and fractional amounts in a rehearsal. Reconcile exported cents and investigate excluded claims. |

## Plan before upgrading

[Upgrade checklist](Upgrades-and-migration) · [Starting versions and settings](Upgrade-compatibility) · [Rehearsal results](Validation-record#upgrade-rehearsal) · [Failure recovery](Upgrade-recovery)

Preserve the external configuration and original encryption key, back up the clinic's annual review lists, check local area codes and rehearse restoring the database and files together. Earlier versions cannot interpret newly hashed PINs. A rollback can require an administrator to reset affected PINs in the previous version. Coordinate this before switching users over.

The candidate pins **carlos-ctl 1.5.2** and **DrugRef 1.0.2**. DrugRef's component version differs from the Debian package version. Use the exact package set for the chosen build and compare the [technical release notes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/release-notes-2026.08.md) with your local configuration.

[Validation record](Validation-record) · [Installation](Installation-and-deployment) · [Upgrades](Upgrades-and-migration) · [Report a problem](Help-and-support)

[Current candidate results and open questions](Validation-record#current-results-and-open-questions) · [What changes when the packages are published](Package-build-and-validation#when-the-release-appears)
