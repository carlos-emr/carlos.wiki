# Integrations and services

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Set up the services CARLOS uses for results, faxing, drug information, and billing.

**For:** System administrators and junior technical staff.

**Planned format:** Overview and how-to guides.

> **Starter page:** This guide is an outline. Detailed instructions still need to be written.

## Planned coverage

### Choose and prepare a connection

- Identify the clinical task, the external service, and the people responsible on each side.
- Check the CARLOS release, installation method, region, supported format, and required credentials.

### Service-specific guides

- Laboratory and report feeds: configure receipt, check patient matching, and investigate missing or rejected reports.
- Fax services: configure sending and receiving where supported, check delivery, and handle failures.
- Drug-reference and billing services: document required setup, updates, and checks for the relevant region.

### Verify and operate

- Follow a test item from the external connection through to the expected screen or record.
- Record normal status, useful logs, common errors, and the escalation contact.

## Existing project references

These references describe the `develop` branch. Check that they match your CARLOS version before using them.

- [Fax provider configuration](https://github.com/carlos-emr/carlos/blob/develop/docs/fax-provider-configuration-and-ux.md)
- [Drug-reference service](https://github.com/carlos-emr/carlos/blob/develop/docs/drugref-service.md)

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [APIs and interfaces](APIs-and-interfaces)
