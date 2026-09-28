# Releases and maintenance

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

A release is more than a tag or package file. Operators need to know which build they are installing, how to verify an asset, what changed for clinics, and how to recover if something goes wrong. This page connects the development checks to the information a clinic needs on upgrade day.

## Know which branch receives a change

The [release process](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/release-process.md) defines `develop` for future work, `release/YYYY.MM` for stabilization and supported fixes, and `main` for published release commits. A fix should start from the oldest supported line it affects and then move forward through later lines. Keep release version metadata appropriate to each branch.

A release preparation changes version metadata, runs required checks, creates an immutable tag, and publishes a WAR, Debian packages, checksums, and provenance. Maintainers verify the tag and assets before announcing the release. Do not reuse a published tag or edit a migration file already present in a published release.

> **SCREENSHOT NEEDED — DEV-RELEASE:** Capture a fictional GitHub release page showing exact version, assets, checksums, and provenance labels. Include the matching About-page build identity; do not imply this capture is a publication approval.

When a release changes staff workflow, configuration, or migration behavior, update [Release notes](Release-notes), operator guides, and clinic pages together. The release process document remains authoritative for actual branch and publication steps.

Keep the release record specific: exact version, assets, checksums, upgrade notes, and the checks performed. Once an issue is fixed after publication, document which build contains the fix rather than quietly changing the description of an older one.

## Related pages

[Contributing code](Contributing-code) · [Release notes](Release-notes) · [Upgrades and migration](Upgrades-and-migration)
