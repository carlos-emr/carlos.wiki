# Development environment

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

A local environment is most useful when it behaves enough like the released application to reproduce a clinic task. This guide gets the services, application, and fictional data into a state where you can see a change in the browser. Use the repository instructions for exact commands and keep credentials out of commits and screenshots.

## Prepare a local workspace

Clone the CARLOS repository and select `release/2026.08` if you are working on this documentation baseline. Install the editor and container tooling required by the project's [development container guide](https://github.com/carlos-emr/carlos/blob/release/2026.08/.devcontainer/README.md). The container starts the application and database services needed for development; use only fictional data. Keep local credentials out of committed files.

Follow the container guide to start the environment and load its test data. Build and launch as described there, then sign in locally and check that a synthetic patient's chart opens. When changing code, rebuild the affected application, refresh the browser, and inspect the application logs. The first build can take longer because dependencies are downloaded.

> **SCREENSHOT NEEDED — DEV-SETUP:** Capture the editor's container status, running services, and CARLOS sign-in page for a release/2026.08 local environment. Hide credentials and any host-specific paths.

If setup fails, separate a container start problem from a build problem and a sign-in problem. Collect the command, error, and relevant log section. The local database can be reset, but check the guide first: reset removes test data and may clear cached build dependencies. This page describes how to prepare the environment; no build was run to write this wiki.

Once you can sign in, try a small end-to-end task before making a code change. If setup fails, note which service failed and the command output; that is more useful than “the environment does not work.” Do not use real patient data in a development database.

## Related pages

[Architecture and codebase](Architecture-and-codebase) · [Contributing code](Contributing-code)
