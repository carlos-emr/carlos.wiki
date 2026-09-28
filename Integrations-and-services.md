# Integrations and services

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Set up the services CARLOS uses for results, faxing, drug information, and billing.

**For:** System administrators and junior technical staff.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Set up one connection at a time

Start with the clinic task: receiving a lab, sending a fax, looking up a medication, or submitting billing. Record the external provider, account owner, credentials, network destination, supported format, and staff member who sees failures. Confirm the connection is supported by this release and the clinic's region before enabling it.

DrugRef is a companion package to the Debian installation; without it, prescription search may return nothing. The fax service has its own provider setup and delivery states. Lab and report feeds must preserve patient matching and route incoming material to the right Inbox. Billing services vary by province and local arrangement. A successful connection test is only the first check: follow a synthetic item from receipt or submission through the staff screen and its final status.

> **SCREENSHOT NEEDED — OP-INTEGRATIONS:** Capture fictional release/2026.08 fax provider settings and a synthetic delivery status. For a lab feed, capture a synthetic result in the destination Inbox. Hide tokens, endpoints, and real patient identifiers.

Use the [fax configuration guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/fax-provider-configuration-and-ux.md) and [drug-reference guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/drugref-service.md) for release details. Keep credentials out of screenshots and issue reports. If a service fails, identify whether CARLOS accepted the item, whether the provider accepted it, and who owns the retry.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [APIs and interfaces](APIs-and-interfaces)
