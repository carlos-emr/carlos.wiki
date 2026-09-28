# Backups and recovery

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Back up clinic data and practise restoring it when something goes wrong.

**For:** System administrators and junior technical staff.

**Planned format:** Step-by-step procedures.

> **Starter page:** This guide is an outline. Detailed instructions still need to be written.

## Planned coverage

### Plan what to protect

- Identify the database, document store, configuration, and credentials needed for a complete recovery.
- Agree how much recent work the clinic could afford to lose and how long recovery may take.

### Keep recoverable copies

- Schedule backups, check failures, and define retention and storage away from the application server.
- Protect encryption keys and explain why a synchronized copy alone does not preserve earlier versions.

### Restore and verify

- Rehearse a restore in an isolated environment, with outbound clinic connections disabled.
- Check records, documents, permissions, and clinic tasks before agreeing to return to service.

## Existing project references

These references describe the `develop` branch. Check that they match your CARLOS version before using them.

- [Administration command reference](https://github.com/carlos-emr/carlos/blob/develop/docs/carlos-ctl.md)

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Upgrades and migration](Upgrades-and-migration)

[Routine server maintenance](Routine-maintenance) · [When CARLOS is unavailable](Downtime-and-return-to-service)
