# Architecture and codebase

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Understand how CARLOS is organized and where to find the code you need.

**For:** Developers, testers, and contributors.

**Planned format:** Explanation.

> **Starter page:** This guide is an outline. Detailed instructions still need to be written.

## Planned coverage

### Find the code

- Map the main source directories to the features they contain.
- Explain page rendering, request handling, business logic, and database access.

### Follow a request

- Trace a clinic action from the browser to the server and back.
- Show where user context, permission checks, validation, and persistence occur.

### Follow work beyond the request

- Describe document storage, PDF output, scheduled work, and external connections where used.
- Explain which components share data and which communicate through a service boundary.

### Plan a change

- Locate the tests and configuration affected by a change.
- Connect the implementation to the clinic workflow it supports.

## Existing project references

These references describe the `develop` branch. Check that they match your CARLOS version before using them.

- [Technical documentation index](https://github.com/carlos-emr/carlos/blob/develop/docs/README.md)
- [Web endpoint conventions](https://github.com/carlos-emr/carlos/blob/develop/docs/struts-web-endpoints.md)

## Related pages

[Database and migrations](Database-and-migrations) · [APIs and interfaces](APIs-and-interfaces)

[Authentication and permissions](Authentication-and-permissions)
