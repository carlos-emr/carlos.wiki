# Installation and deployment

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Install CARLOS and check that it is ready for clinic setup.

**For:** System administrators and junior technical staff.

**Planned format:** Guided setup.

> **Starter page:** This guide is an outline. Detailed instructions still need to be written.

New to servers? Start with [Server basics](Server-basics). The walkthrough will explain each command, where to run it, and how to confirm the result.

## Planned coverage

### Plan the installation

- Choose the release and installation method, and check their current status.
- Explain which tasks the package handles and which need separate setup; link other methods only when maintained for that release.
- Confirm the server, storage, network, domain name, and access requirements.

### Install and configure

- Explain where to run each command and what it changes.
- Install the required components and complete the initial settings.
- Obtain the matching release files, verify available checksums, and identify the database, document, and configuration locations.

### Check before clinic setup

- Check services, the sign-in page, database access, and the configured supporting services.
- Set up backups and verify the recovery procedure.

### If setup stops partway through

- Explain how to recognize the failed stage and collect useful output.
- Identify what can be retried and when recovery or a fresh installation is required.

## Existing project references

These references describe the `develop` branch. Check that they match your CARLOS version before using them.

- [Installation guide](https://github.com/carlos-emr/carlos/blob/develop/docs/install-deb.md)

## Related pages

[Server security](Server-security) · [Clinic configuration](Clinic-configuration)

[Requirements and compatibility](Requirements-and-compatibility) · [Prepare your clinic for CARLOS](Preparing-your-clinic)
