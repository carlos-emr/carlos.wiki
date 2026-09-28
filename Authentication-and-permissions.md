# Authentication and permissions in the code

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Understand how CARLOS identifies the user and checks whether a request is allowed.

**For:** Developers changing sign-in, sessions, or access to records.

**Planned format:** Explanation and implementation guides.

> **Starter page:** This guide is an outline. Detailed instructions still need to be written.

## Planned coverage

### Trace a request

- Follow sign-in, session handling, and the user context passed through a request.
- Locate the permission checks for the operation and the patient or record involved.

### Change protected behaviour

- Use the project’s existing permission checks and request protections.
- Handle missing, expired, or insufficient access without exposing patient information.

### Test access

- Test both permitted and denied requests with appropriate test accounts.
- Check that users cannot act on records outside their allowed access.

## Existing project references

These references describe the `develop` branch. Check that they match your CARLOS version before using them.

- [Project security policy](https://github.com/carlos-emr/carlos/blob/develop/SECURITY.md)
- [Session management](https://github.com/carlos-emr/carlos/blob/develop/docs/session-management-and-logout-broadcast.md)
- [Request forgery protection](https://github.com/carlos-emr/carlos/blob/develop/docs/csrf-protection-architecture.md)

## Related pages

[Accounts, roles, and access](Accounts-roles-and-access) · [Architecture and codebase](Architecture-and-codebase) · [Testing and quality](Testing-and-quality)
