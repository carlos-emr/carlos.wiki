# Writing guide and page templates

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

Use these notes and templates when writing a CARLOS guide.

**On this page:** [Audience](#write-for-the-reader) · [Guide types](#choose-a-guide-type) · [Page structure](#structure-a-helpful-page) · [Templates](#page-templates) · [Presentation](#presentation-and-accessibility) · [Review](#review-checklist)

## Write for the reader

### Using CARLOS

Assume the reader knows their clinic work but is new to the application. Use familiar task titles such as “Book an appointment”. Explain unfamiliar application terms on first use. Write one action per step, name the on-screen control, and describe what happens next.

Write walkthroughs for someone doing the work in clinic. Start with the situation they face, then follow the actions in order: what to check, what to enter, how to confirm it saved, and who handles the next step. Include the branches that matter, such as an existing patient versus a new registration or follow-up that remains outstanding.

Keep trainer instructions and practice-session setup out of clinical workflows. Use fictional details in screenshots and examples to protect patient privacy, while keeping the procedure itself true to everyday work.

Address the reader as the person doing the task: “Open the patient’s chart” or “Arrange the follow-up appointment”. A fictional patient can give the example context, but the steps should read as instructions for the reader’s own work.

Keep server commands and code out of these guides. If a task requires technical help, explain when to contact support and link a separately labelled technical guide.

### Technical documentation: running CARLOS

Write for a junior technician who is learning the environment. State the knowledge needed and link an introduction for each unfamiliar tool. Explain where each command runs: the reader’s computer, a practice server, or the live server. State the required account, working directory, and privileges.

Before a command, explain its purpose and effects. Identify values the reader must replace. After it, show the expected output or another way to check success. Explain likely failures and when to stop for help. For changes to data or availability, include backup requirements, service impact, and a verified recovery path.

Explain the commands as you go. Put detailed reference links after the walkthrough.

### Technical documentation: developing CARLOS

State language and tool prerequisites, then explain CARLOS-specific conventions. Connect components to their purpose, show a small working example, and explain how to build or test it. Describe the expected result and link the maintained source reference.

### Shared material

Keep a single guide for a task used by several roles, and link to it from each relevant overview. Help, definitions, release information, and contribution guidance are shared. Where the actions differ by audience, use clearly labelled sections or separate task guides with cross-links.

### Tone

Write as you would explain a task to a colleague. Name the task directly: “Book an appointment” is clearer than “Manage the flow of the clinic’s day”. Use familiar words and natural contractions where they fit.

Keep useful details and cut sentences that only announce what the page will explain. Be friendly without adding slogans or repeated encouragement. Read the draft aloud; if a sentence sounds stiff, simplify it. Keep labels, warnings, and technical terms consistent across pages.

## Choose a guide type

Once you know who you’re writing for, choose the format that fits what they need:

| Need | Guide type | What to write |
| --- | --- | --- |
| Follow work from start to finish | Walkthrough | A real workflow in order, including decisions, checks, and handoffs between staff. |
| Complete a job | Task guide | One outcome, prerequisites, steps, and a success check. |
| Look up a detail | Reference | Fields, allowed values, defaults, limits, and the versions they apply to. |
| Understand the system | Explanation | How something works, why it works that way, and links to related tasks. |
| Resolve a problem | Troubleshooting | The problem, possible causes, checks, fixes, and when to ask for help. |

A walkthrough can link several task guides; an explanation can link a reference. Make the purpose clear instead of combining every kind of detail into one long procedure.

### Grow the stubs carefully

Keep a stub short: a purpose, audience, status, and the main topics to cover. Group those topics when it makes the scope easier to scan. Screen-by-screen steps, commands, and worked examples belong in the later draft, after checking the application.

Use **Planned format** and **Planned coverage** on each starter page to see what needs writing. Broad module pages, such as appointments or billing, will become short topic overviews linking focused task guides as those guides are written. Keep their existing URLs.

Create a separate task page when it has a distinct outcome and enough verified content to be useful. Keep small variations together. Do not generate a separate empty page for every planned bullet.

Before documenting behaviour, verify that the feature exists in the relevant CARLOS release and configuration. Add province, external service, and permission prerequisites where they affect the task.

## Structure a helpful page

Start with a descriptive title, links back to its section, the audience, and the outcome. Keep prerequisites and essential cautions visible. Use numbered steps for a procedure and bullets for independent items.

Add an **On this page** list to longer guides. Finish with expected results, troubleshooting, and the next useful task. Completed guides record the verified CARLOS version, relevant configuration, and review date. Only update the review date after checking the instructions again.

## Page templates

Copy the appropriate outline and replace the drafting instructions. Keep **Draft guide** until verification is complete. Expand a template below to view it.

<details>
<summary>Template: everyday clinic task</summary>

```markdown
# Task title

[Home](Home) / [Using CARLOS](Using-CARLOS)

State the outcome in one sentence.

**For:** Name the clinic roles.
**Status:** Draft guide.
**Verified version and setup:** Not yet verified.
**Last reviewed:** Not yet reviewed.

## Before you begin

Explain the account access and information needed.

## Complete the task

1. Name the screen and the control to select.
2. Describe the next action and what the reader should see.

## Check the result

Explain how to confirm the task is complete.

## If something looks different

Describe common problems and when to contact clinic support.

## Next steps

Link the next task and relevant shared help.
```

</details>

<details>
<summary>Template: installation or maintenance procedure</summary>

```markdown
# Technical task title

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Explain the goal and when to use this procedure.

**For:** Name the reader and assumed skills.
**Status:** Draft guide.
**Verified version and environment:** Not yet verified.
**Last reviewed:** Not yet reviewed.

## Before you begin

List tools, access, machine, working directory, and prerequisites.
Explain service impact, backup needs, and recovery preparation.

## Follow the procedure

1. Explain the purpose and effect of the step.
2. Supply a command with its language identified.
3. Explain replacement values, expected output, and failure handling.

Repeat this pattern for each step. Keep commands separate from output.

## Verify the result

Describe a concrete success check and expected outcome.

## If the procedure fails

State when to stop, what information to collect, and how to recover.

## Next steps and reference

Link the next task and maintained technical reference.
```

</details>

<details>
<summary>Template: developer explanation or task</summary>

```markdown
# Developer topic

[Home](Home) / [Technical documentation](Technical-documentation) / [Developing CARLOS](Developer-guide)

Explain the problem, outcome, and relevant application workflow.

**For:** Name the reader and prerequisite knowledge.
**Status:** Draft guide.
**Verified version and setup:** Not yet verified.
**Last reviewed:** Not yet reviewed.

## Before you begin

Link environment setup and required concepts.

## How it works

Explain the components and their responsibilities.
Add a small diagram if it clarifies the relationships.

## Work through an example

Explain the code or change, its location, and expected behaviour.

## Verify your work

Give the relevant build or test steps and success criteria.

## Troubleshooting and next steps

Explain likely problems and link source references and related guides.
```

</details>

## Presentation and accessibility

Use descriptive links, short paragraphs, and headings in order. Use small tables for comparisons; use prose and lists for longer explanations.

Keep instructions available as text. Give screenshots meaningful alternative text and a caption identifying the screen and verified version. Store approved images with the wiki, use fictional data, and check both the main screen and surrounding browser content. Add printable reference files only when the equivalent guidance is also readable in the wiki.

Use labelled blockquotes for notes that must stand out. Never make meaning depend on colour or an icon. Within a guide, keep prerequisites, warnings, and recovery instructions outside collapsed sections; reserve those sections for optional examples or deeper explanations. In the sidebar, expandable topic groups can hold links, with section overviews and the full contents always visible.

Use language-labelled code fences for commands, code, and output. Use Mermaid when a diagram clarifies a process or relationship, and include a text explanation beside it. Keep the diagram small and readable in light and dark themes.

Follow the [wiki design review](Wiki-design-review) for supported features and preview checks.

## Review checklist

- [ ] An intended reader can follow the guide without unexplained assumptions.
- [ ] Steps and examples have been verified against the stated version and setup.
- [ ] Success checks and common failures are explained.
- [ ] Sensitive data is absent from text, screenshots, and output.
- [ ] Reused material has compatible terms and the required [attribution](License).
- [ ] Links, headings, code blocks, and optional sections render correctly.
- [ ] Essential information is visible on a narrow screen and usable with a keyboard.
- [ ] Related guides and the contents page link to the finished page.

These checkboxes are an editorial checklist; they do not track an individual reader’s progress.

[Back to top](#writing-guide-and-page-templates)
