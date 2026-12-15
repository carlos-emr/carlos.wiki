# Server configuration reference

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Configuration is easier to manage when you first identify which service owns the setting. A browser-facing address, a database connection, and an application preference may live in different places and take effect in different ways. Use this reference to find the right file or control, then make one deliberate change at a time.

## Find the setting to change

All operator-owned files for the Debian installation live under `/etc/carlos-emr/`. Record the current value and the reason for a change. Edit one setting at a time, apply it with the matching command, and check the affected clinic task. The package preserves operator files on upgrade; compare them with new shipped examples when upgrading.

| File | Holds | Apply or check |
| --- | --- | --- |
| `carlos-emr.env` | Hostname, listen address, heap, timezone, initial province | `sudo carlos-ctl init-config`; read any restart instruction it prints. |
| `carlos.properties` | Application settings | `sudo carlos-ctl restart`, then `check`. |
| `backup.env` | Restic repository and password | Run `sudo carlos-ctl backup full` and `backup verify`. |
| `modsecurity/` | Web application firewall policy and exclusions | `sudo carlos-ctl waf reload`, then check a representative request. |
| `tomcat/` | Private Tomcat configuration | Restart and check. |

For every bundled application key, its accepted value format, and the value used when no operator override is present, use the [`carlos.properties` reference](Carlos-properties-reference). It also lists commented opt-in settings and identifies values that must match the installation.

`carlos-emr.env` is read by systemd, so shell expansions and command substitution are not evaluated. Keep secrets out of shared tickets and screenshots. Store a separate copy of the backup password off the host; losing both that copy and `backup.env` makes retained backups unreadable. Consult the [operator reference](https://github.com/carlos-emr/carlos-ctl/blob/4d2d2e95b025fbd4eca8677a108957a0dd70ec67/docs/carlos-ctl.md) before changing a setting whose effect is unclear.

## Check storage before moving data

Test custom storage on an isolated host under the same permissions and mount options. Include each path in backup and recovery planning. Use fictional files for the trial.

| Workload | Requirements | Acceptance check |
| --- | --- | --- |
| Documents, incoming queues and recycle directories | `DOCUMENT_DIR`, `INCOMINGDOCUMENT_DIR` queues and their `*_deleted` directories need hard links within the respective filesystems. Allow private staging, publishing and source removal by the service account. | File a test PDF, verify every page and test recycling. Allow a full extra copy per simultaneous operation plus PDF scratch space. Source and destination can be separate filesystems. |
| Ontario claim and HTML output | `HOME_DIR` needs write access, file locking and either hard links or the supported Linux no-replace rename and file identity operations. | Test generation in an isolated billing rehearsal. Reconcile both files and provider records before retrying a failed generation. Leave the lock file in place. |
| Annual review overrides | Use the dedicated [planner configuration directory](Upgrade-compatibility#annual-review) with locking and atomic replacement outside all upload directories. | Reopen an approved change after restart and verify the printed result. |

The [document storage notes](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#incoming-document-storage) and [Ontario billing requirements](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/install-deb.md#ontario-billing-output-storage) explain failed publication and cleanup. If the outcome is uncertain, compare source, destination and application records before retrying.

## Check the installed software

For a support inventory, record the installed versions alongside the [CARLOS package set](Download-and-verify-packages). These commands read package metadata and leave configuration unchanged.

```bash
dpkg-query -W openjdk-25-jre-headless mariadb-server nginx
dpkg-query -W tomcat11-common libtomcat11-java
dpkg-query -W modsecurity-crs libnginx-mod-http-modsecurity
```

![Installed Ubuntu package versions for OpenJDK, MariaDB, nginx, Tomcat libraries and ModSecurity integration](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/system-stack.png)

*Package revisions can increase through Ubuntu updates. This inventory is from the isolated Ubuntu 26.04 rehearsal.*

## Before a restart

- Identify the external file the service actually loads. The package normally uses `/etc/carlos-emr/carlos.properties`. Review any older service-account home override. Preserve the original `encryption.util.secret.key` securely with the rest of the recovery set. `ENCRYPTION_KEY` alone does not configure CARLOS. A replacement key cannot decrypt previously stored data.
- Ensure the external file retains `AbandonOldChart=true`. A bundled resource alone cannot carry that choice through a rollback. A preflight failure calls for correcting the specific file and permissions, keeping access restricted.
- For [interrupted note editing](Note-locks-and-recovery), `casemgmt.note_lock_timeout_minutes` controls idle expiry. Default 5 minutes, range 2–1440. An editor that is still renewing its lock is active. Investigate repeated disconnects before changing the timeout.

[Startup and key recovery](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/startup-encryption-key.md) · [Backups](Backups-and-recovery)

## Related pages

[Install CARLOS on Ubuntu](Installation-and-deployment) · [Clinic configuration](Clinic-configuration) · [Server security](Server-security)

[Administration commands](Administration-command-reference)
