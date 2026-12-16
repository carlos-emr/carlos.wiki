# Development environment

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

[Read the code behind the Documents folders](Developer-document-folders) · [Run one Playwright exercise](Developer-playwright-walkthrough)

A local CARLOS instance lets you follow a clinic task in the browser while you change the code behind it. Set up the services and fictional data first, then check that you can sign in and open a chart. The repository instructions give the exact commands for this release.

## Prepare a local workspace

Clone the CARLOS repository and check out [6835fa59bad](https://github.com/carlos-emr/carlos/commit/6835fa59bad1d0febd437c206fd0ea4045b0a69a) to reproduce this beta11 review. Install the editor and container tooling required by the project's [development container guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/.devcontainer/README.md). The container starts the application and database services needed for development; use only fictional data. Keep local credentials out of committed files.

Follow the container guide to start the environment and load its test data. Build and launch as described there, then sign in locally and check that a synthetic patient's chart opens. When changing code, rebuild the affected application, refresh the browser, and inspect the application logs. The first build can take longer because dependencies are downloaded.

Once you can sign in, try a small task in the browser before making a code change. If setup fails, identify whether the container, build, or sign-in failed and save the command output and relevant log section. Check the container guide before resetting the local database: a reset removes test data and may clear cached build dependencies.

## Related pages

[Architecture and codebase](Architecture-and-codebase) · [Contributing code](Contributing-code)
