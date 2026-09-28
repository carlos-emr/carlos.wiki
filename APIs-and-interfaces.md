# APIs and interfaces

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Before using an interface, identify the job it needs to do and which account is allowed to do it. The same patient data can appear through a browser workflow, an import, or an API, but their permissions and error handling may differ. This page helps you locate the maintained interface and verify its behavior against a fictional record.

## Choose an interface for a real task

Identify the release and the data the client needs before choosing REST, SOAP, or another integration route. Check whether the endpoint is available and supported for that task, which account or token it needs, and what patient or provider scope applies. Use the project's [API collection index](https://github.com/carlos-emr/carlos/blob/release/2026.08/docs/api-collections-index.md) as an entry point; inspect the release source and endpoint tests for actual request and response behavior.

An interface entry should show method and path, authentication, required fields, response shape, errors, and repeat-request behavior. Test against fictional records. Confirm that a successful response refers to the intended patient and that a failed request did not partly change data. Never place a production token or patient record in an example or issue.

> **SCREENSHOT NEEDED — DEV-API:** Capture a release/2026.08 API client request against fictional data, showing authentication method without the secret, response status, and a matching application record. Include the exact endpoint version.

If an older integration guide describes a different protocol or endpoint, use the current release's code and tests to settle the difference. A route present in source is not a promise of unrestricted access or a public compatibility guarantee.

Treat an API response as part of a workflow, not as proof by itself. Check that the application shows the expected record and status, and that a failed request leaves the right audit trail. Keep tokens and payloads with patient information out of examples and public issues.

## Related pages

[Integrations and services](Integrations-and-services) · [Testing and quality](Testing-and-quality)

[Authentication and permissions](Authentication-and-permissions)
