# Contributing to the wiki

[Home](Home) / [Contents](Contents)

You can help by correcting a term, explaining a task, or pointing out something confusing. Contributions from clinic staff and technical readers are welcome.

**On this page:** [Choose a topic](#choose-something-to-improve) · [Write a guide](#improve-a-guide) · [Examples](#use-clear-safe-examples) · [License](#license-your-contribution) · [Navigation](#keep-navigation-consistent) · [Review](#review-before-marking-a-guide-ready)

## Choose something to improve

Use the [documentation roadmap](Documentation-roadmap) to find review priorities, or choose a page from the [contents](Contents). Keep each guide focused on a task and its intended audience.

If you cannot edit the wiki, [open a documentation issue](https://github.com/carlos-emr/carlos/issues/new/choose) with the page title, the proposed correction, and the reason for it. Follow the project’s [contribution guide](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/CONTRIBUTING.md) and [code of conduct](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/CODE_OF_CONDUCT.md).

## Improve a guide

Use the [writing guide and audience-specific templates](Writing-guide). There are templates for clinic tasks, server procedures, and developer guides.

1. State who the guide is for and what the reader will accomplish.
2. Identify the CARLOS version, relevant configuration, and permissions used to verify it.
3. List what the reader needs before starting.
4. Write numbered steps using the labels people see in the application.
5. Describe the expected result and common problems.
6. Link related tasks and identify the build and configuration you used.

Use plain language and explain unfamiliar terms. Clinic guides should describe CARLOS screens and records in the context of real work, while server commands stay in the technical section.

For a visit example, follow the related CARLOS screens and show what the application records at each point. It is fine to explain how an Inbox, tickler, or message can support a clinic’s process. Do not tell clinics which process to adopt, who must cover work, when to escalate, or how to make a clinical decision.

## Use clear, safe examples

Use fictional patients and synthetic data in examples and screenshots. Check the entire image, including browser tabs and background windows, for identifying details. Add useful alternative text to images, and write out essential instructions so readers do not have to rely on a screenshot.

Technical guides should state which environment a command is intended for and explain the effect of actions that change data or service availability.

## License your contribution

Original wiki contributions are shared under **CC BY-SA 4.0**, with copyright retained by their contributors. Read [Documentation license and attribution](License) before adding material.

Write in your own words. When reusing text, diagrams, or images, check that their terms permit the reuse and preserve all required attribution and notices. A link to a reference does not give permission to copy it. Code excerpts retain their original software license.

## Edit the GitHub wiki checkout

Select **Edit** on a wiki page for a small change. For connected changes or new images use the wiki’s separate Git repository. Start from a clean directory and check the current remote branch.

```bash
git clone https://github.com/carlos-emr/carlos.wiki.git
cd carlos.wiki
git status -sb
git log -1 --oneline
```

Review the Markdown and new image files together. Stage only intended files and run `git diff --cached --check` and `git diff --cached --stat`. Inspect the rendered pages and links. Coordinate with other editors if the remote advanced. A push to the wiki’s default branch publishes the change directly. An application pull request cannot update that checkout.

## Keep navigation consistent

- Give each topic a descriptive title and a stable filename, such as `Patient-registration.md`.
- Link wiki pages by their page name without the file extension: `[Patient registration](Patient-registration)`.
- Include a link back to the relevant section overview and add related pages.
- Link each new page from [Contents](Contents) and its topic overview. The sidebar has twelve overview links plus Home, Contents and Get help. Use the [screenshot guide](Developer-guide-screenshots) for examples and the image index.
- Link to maintained project references where appropriate. Identify the branch or release so readers can judge whether the instructions apply.

## Review before marking a guide ready

Have someone familiar with the task check it against the stated CARLOS version and configuration. Verify links, steps, terminology, and examples. For an illustration, follow the [capture queue](Screenshot-capture-queue) and check the guide text against the screen before adding the image. Record the exact version and observed result.

## Related pages

[Writing guide](Writing-guide) · [Wiki design review](Wiki-design-review) · [Documentation roadmap](Documentation-roadmap) · [Contributing code](Contributing-code) · [Help and support](Help-and-support)
