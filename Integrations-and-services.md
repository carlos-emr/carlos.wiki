# Integrations and services

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

A successful connection test does not always mean a message reached the right chart or destination. For each integration, identify the sender, the handoff into CARLOS, and the screen where staff can see the outcome. The lab, fax, drug, and PDF services each have different checks along that path.

## Set up one connection at a time

Start with the clinic task: receiving a lab, sending a fax, looking up a medication, or submitting billing. Record the external provider, account owner, credentials, network destination, supported format, and staff member who sees failures. Confirm the connection is supported by this release and the clinic's region before enabling it.

DrugRef is a companion package to the Debian installation; without it, prescription search may return nothing. The fax service has its own provider setup and delivery states. Lab and report feeds must preserve patient matching and route incoming material to the right Inbox. Billing services vary by province and local arrangement. A successful connection test is only the first check: follow a synthetic item from receipt or submission through the staff screen and its final status.

> **SCREENSHOT NEEDED — OP-INTEGRATIONS-FAX:** Show fictional fax provider settings with credentials and endpoints hidden, plus a synthetic delivery status.

> **SCREENSHOT NEEDED — OP-INTEGRATIONS-LAB:** Show a synthetic lab result in the destination Inbox with its patient match and route to clinical review visible.

Use the [fax configuration guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/fax-provider-configuration-and-ux.md) and [drug-reference guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/drugref-service.md) for release details. Keep credentials out of screenshots and issue reports. If a service fails, identify whether CARLOS accepted the item, whether the provider accepted it, and who owns the retry.

When you change a connection, use fictional records or an agreed safe test and ask the receiving team to confirm the result. Record the time, message identifier, and status without copying sensitive payloads. Give staff a clear contact when an external service is delayed.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [APIs and interfaces](APIs-and-interfaces)
