# Developing CARLOS

[Home](Home) / [Technical documentation](Technical-documentation) / Developing CARLOS

Start with a clinic task, then follow it into the code. The guides here help you set up a local environment, find the code behind a screen, make a small change, and check its behavior before review. Basic programming and Git experience are enough to begin; the pages explain the CARLOS parts as you reach them. The [clinic guides](Using-CARLOS) show the work your change needs to support.

[Build Debian packages](Package-build-and-validation) · [What was tested in beta11](Validation-record) · [Reproduce a clinic workflow](Practice-clinic)

## Start here

| Follow a feature | What you’ll check |
| --- | --- |
| [Start with a clean checkout](Development-environment) | Build locally, find a fictional record and run the six booking tests. |
| [From the folder switch to Java](Developer-document-folders) | Find the visible label, provider property and action that builds the list. |
| [Reproduce a guide with Playwright](Developer-playwright-walkthrough) | Run a focused check and see exactly what it asserts. |
| [Capture a walkthrough](Developer-guide-screenshots) | Show a saved result, add an image and check the published page. |

Set up a local copy with [Development environment](Development-environment), then take one task through [Make your first code change](Your-first-code-change). The [architecture guide](Architecture-and-codebase) helps when you need to trace a request; [Testing and quality](Testing-and-quality) and [Contributing code](Contributing-code) cover the checks and review that follow.

To see the clinic work behind a feature, use [Using CARLOS](Using-CARLOS). If you maintain a server, [Running CARLOS yourself](System-administration) covers that work.

**Try a focused change** · [Trace the installer email question](Package-build-and-validation#why-did-the-installer-skip-the-email-question) · [Follow the report export](Developer-report-export) · [Find every use of a screenshot](Developer-guide-screenshots#find-every-guide-using-a-screenshot)

## Repeat a documentation check

1. [Build the three training states](Developer-training-install) and identify the package in About.
2. [Run the four selected browser checks](Developer-screen-tests) on the appropriate province.
3. [Compare actual PDF and CSV files](Developer-verify-downloads) with the screen that produced them.
4. [Review the route from Home](Developer-review-route) and confirm saved results after reopening.

## In this guide

These guides cover a change from local setup through review and release.

| Topic | What it covers |
| --- | --- |
| [Development environment](Development-environment) | Build and run CARLOS on a development machine. |
| [Make your first code change](Your-first-code-change) | Try a small change, test it, and prepare it for review. |
| [Architecture and codebase](Architecture-and-codebase) | Understand how CARLOS is organized and where to find the code you need. |
| [Database and migrations](Database-and-migrations) | Understand the database structure and how to change it. |
| [APIs and interfaces](APIs-and-interfaces) | Connect to CARLOS through its APIs and other interfaces. |
| [Testing and quality](Testing-and-quality) | Write tests and check your changes before submitting them. |
| [Contributing code](Contributing-code) | Prepare and submit a code change for review. |
| [Authentication and permissions](Authentication-and-permissions) | Trace sign-in, sessions, and access checks in the code. |
| [Releases and maintenance](Release-and-maintenance-process) | Prepare changes for release and maintain supported versions. |

## Related pages

[All documentation](Contents) · [Help and support](Help-and-support) · [Glossary](Glossary)

## Maintain the project and wiki

**Maintain the project**

- [Documentation license and attribution](License)

**Maintain the wiki**

- [Contributing to the wiki](Contributing-to-the-wiki)
- [Writing guide and page templates](Writing-guide)
- [Review navigation, readability and images](Wiki-design-review)
- [Keep the manual current](Documentation-roadmap)

## Follow a record and repeat a test

- [Trace one booking and one PDF from the screen to the database](Developer-record-map)
- [Follow a translated button from the browser to the JSP](Developer-label-check)
- [Add a focused test for the Paste button](Developer-booking-test)
