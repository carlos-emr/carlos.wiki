# Architecture and codebase

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

The fastest way into a large codebase is to follow one familiar clinic action. An appointment being saved, for example, crosses a browser view, request handling, application logic, and storage. Tracing that path gives you a practical map and shows where validation and permission checks belong.

## Follow a clinic action through the code

CARLOS is a Java web application. Browser pages and scripts live under `src/main/webapp/`. Java request handlers, services, managers, and data access code live under `src/main/java/`; tests are under `src/test/`. The application uses MariaDB for structured records, a document directory for files, and separate services for drug data and PDF rendering.

Start with a visible clinic action, such as saving an appointment. Find its page or form in `src/main/webapp/`, follow the request mapping to Java code, then locate the service and data-access methods it calls. Read the permission check and validation before changing persistence. Search for tests and other callers before editing a shared helper.

```mermaid
flowchart LR
    Browser --> Front[nginx and WAF]
    Front --> Handler[Tomcat request handler]
    Handler --> Service[Service or manager]
    Service --> Database[(MariaDB)]
    Service --> Documents[(Document store)]
```

In words: the browser reaches the web front door, which passes an allowed request to a Tomcat handler. That handler calls application logic, which may read or write the database or document store. Individual actions can use other components. The [development environment](Development-environment) gets the code running locally; the [database guide](Database-and-migrations) covers persistent changes.

> **SCREENSHOT NEEDED — DEV-ARCH:** Capture an editor showing one release/2026.08 request's web entry point, Java handler, and matching test in a compact file tree. Use an appointment or demographic example and label the links between files.

Before editing a shared component, look for its other callers and tests. A change that fixes one screen can alter another workflow that uses the same service. Keep the user action in view as you move through the code; it is the clearest way to explain the change in a review.

## Related pages

[Database and migrations](Database-and-migrations) · [APIs and interfaces](APIs-and-interfaces)

[Authentication and permissions](Authentication-and-permissions)
