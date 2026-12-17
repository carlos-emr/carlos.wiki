# Development environment

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

[Read the code behind the Documents folders](Developer-document-folders) · [Run one Playwright exercise](Developer-playwright-walkthrough)

A local CARLOS instance lets you follow a clinic task in the browser while you change the code behind it. Set up the services and fictional data first, then check that you can sign in and open a chart. The repository instructions give the exact commands for this release.

## Prepare a local workspace

For a first code change, use the **development container**. It supplies the local database, application server and test data. If you’re testing package prompts or an upgrade, use the [Ubuntu training installation](Developer-training-install) on a separate disposable host.

### Start from the same code

Use Git, Docker and VS Code with the Dev Containers extension. Check that the local ports required by the [project setup guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/.devcontainer/README.md) are free. Keep this environment private. The sample accounts and data are for local testing.

```bash
git clone https://github.com/carlos-emr/carlos.git
cd carlos
git switch --detach 6835fa59bad1d0febd437c206fd0ea4045b0a69a
git rev-parse --short=12 HEAD
```

You should see **6835fa59bad1** for this exercise. A detached checkout is fine for comparison. Create a branch before making changes.

![Revision, clean detached checkout and beta11 version in the project POM](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-devhead.png)

### Build and deploy locally

1. Open the repository root in VS Code. Choose **Dev Containers → Reopen in Container**. Wait for the database health check and workspace setup.
2. In the container terminal, run **make clean**, then **make install**. These commands use the project’s [development script](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/.devcontainer/development/scripts/make). A host shell with ordinary Make won’t give you the same commands.

```bash
make clean
make install
```

![Source checkout with the development scripts and the Maven package and war exploded goals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-devbegin.png)

3. Check the build output before troubleshooting the browser. The version comes from the project POM. For this checkout look for **target/carlos-2026.08.0-beta11/WEB-INF**. The deployment script copies the expanded application to Tomcat under **carlos**.

```bash
ls -d target/carlos-*/WEB-INF/{classes,lib}
```

![Classes and libraries from the versioned build with its deployment name carlos](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-devtree.png)

### Find one record

Open `http://localhost:8080/carlos` on the development computer. Use the development account in [Access the application](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/.devcontainer/README.md#access-the-application). Complete the password change if prompted. Check the account name beside **Log Out**.

![Empty Username, Password and PIN boxes above the blue Sign in button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-your-first-day-arrform.png)

On the schedule, use **Search** to find an existing **FAKE** record. Check the number and open **M** or its number link. If you have a separate empty training installation, [create the practice pair](Demo-practice-pair) first. Here’s a sample from the packaged training build. Names and numbers depend on your seed data.

![Master Record with a fictional surname and number in the local training build](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-lab01.png)

### Run a focused test

From the repository root in a shell with Node.js installed, use the unmodified test first. We ran it with Node 24. It needs no CARLOS login.

```bash
node --test --test-reporter=spec scripts/appointment-booking-visibility.test.js
```

![Six passing tests for the visibility of booking controls and location choices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-devnode.png)

**Six passed, zero failed** on the pinned source. The seventh case in [the Paste button exercise](Developer-booking-test#add-one-case) is a local edit you add yourself. See [two bookers in the same slot](Demo-held-slot) for the screen behaviour behind the first test.

### If you don’t get that far

| Where you stopped | Check next |
|---|---|
| No container prompt | Docker is running, the folder contains **.devcontainer**, and another service hasn’t taken a required port. Apple Silicon needs Linux amd64 emulation for the application container. |
| Build stopped | Look for the first Maven error. Check the Java runtime, dependency downloads and the selected revision. Keep the database volumes intact while investigating. |
| Build finished but the page won’t open | Check the deployment output and Tomcat log. Confirm the local port and **/carlos** path. Give startup time to finish. |
| Sign-in works but Search is empty | Check the database and seed data. A newly installed clinic without demo data is intentionally empty. |
| The test count differs | Compare the checkout, Node version and local diff with the starting point. Run the single file before the combined test set. |

**Evidence for this example.** We checked the pinned source, the built application directory, local package sign-in and the Node test. The VS Code launch sequence follows the project configuration. The browser pictures came from the Ubuntu package installation.

## Related pages

[Architecture and codebase](Architecture-and-codebase) · [Contributing code](Contributing-code)
