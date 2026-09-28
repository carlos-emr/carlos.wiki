# Writing guide and page templates

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

Use these notes and templates when writing a CARLOS guide.

**On this page:** [Audience](#write-for-the-reader) · [Guide types](#choose-a-guide-type) · [Page structure](#structure-a-helpful-page) · [Templates](#page-templates) · [Presentation](#presentation-and-accessibility) · [Review](#review-checklist)

## Write for the reader

### Using CARLOS

Assume the reader knows their clinic work but is new to the application. Use familiar task titles such as “Book an appointment”. Explain unfamiliar application terms on first use. Write one action per step, name the on-screen control, and describe what happens next.

Write walkthroughs around the CARLOS screens someone uses for a real task. Start with the situation, then show the navigation, fields, save action, and displayed result. Explain how related records fit together, such as an Inbox result and a tickler, without setting the clinic’s rules for who reviews them or when.

Keep trainer instructions and practice-session setup out of clinic guides. Use fictional details in screenshots and examples to protect patient privacy, while describing the controls as people use them during ordinary work.

Address the reader as the person using the tool: “Open the patient’s chart” or “Check the tickler’s assignee and date.” A fictional patient can give the example context, but leave care decisions, staffing, coverage, escalation, and local office processes to the clinic.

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
| Move through related screens | Walkthrough | A real use case showing navigation, records, and status changes without prescribing a clinic process. |
| Complete a job | Task guide | One outcome, prerequisites, steps, and a success check. |
| Look up a detail | Reference | Fields, allowed values, defaults, limits, and the versions they apply to. |
| Understand the system | Explanation | How something works, why it works that way, and links to related tasks. |
| Resolve a problem | Troubleshooting | The problem, possible causes, checks, fixes, and when to ask for help. |

A walkthrough can link several task guides; an explanation can link a reference. Make the purpose clear instead of combining every kind of detail into one long procedure.

### Keep guides current

Keep a guide focused on the reader's task. Group a long procedure into meaningful stages; link a reference when details would interrupt the workflow. The 2026.08 guides were checked against source but need a live screen review where marked.

Use the [screenshot capture queue](Screenshot-capture-queue) for marked views. Check the written steps against the running screen first, then replace the marker with an approved image and useful alternative text. Record the exact build and review date. Keep the existing page URLs when improving broad guides.

Create a separate task page when it has a distinct outcome and enough content to be useful. Keep small variations together.

Before documenting behaviour, verify that the feature exists in the relevant CARLOS release and configuration. Add province, external service, and permission prerequisites where they affect the task.

## Structure a helpful page

Start with a descriptive title, links back to its section, the audience, and the outcome. Keep prerequisites and essential cautions visible. Use numbered steps for a procedure and bullets for independent items.

Add an **On this page** list to longer guides. Finish with expected results, troubleshooting, and the next useful task. Completed guides record the verified CARLOS version, relevant configuration, and review date. Only update the review date after checking the instructions again.

## Page templates

Choose the shape that fits the reader’s work, then replace every drafting note with useful prose. A short procedure needs steps; a screen explanation may need headings and a labelled image instead. Record the exact build and review date when you verify the page on a running installation. Expand a template below to view it.

<details>
<summary>Template: everyday clinic task</summary>

```markdown
# Task title

[Home](Home) / [Using CARLOS](Using-CARLOS)

Describe the situation that brings someone to this task, what they need to know before acting, and why the result matters. Write to the person doing the work.

## Before you begin

Explain the patient context, account access, and information needed in connected prose.

## Complete the task

1. Name the screen and the first action, with the check that prevents a mistake.
2. Continue through the relevant CARLOS screens. Explain what each one records and how its status is displayed.

Add a separate **SCREENSHOT NEEDED** marker beside each view that would help the reader recognize a control or state. Describe the fictional data and the exact part of the screen to show.

## Check the result

Explain how to confirm the task was saved, sent, or assigned, whichever applies. Those are different outcomes.

## If something looks different

Describe the exception a reader is likely to meet and when to contact clinic support.

## Next steps

Link related tools and shared help. Explain where an unfinished item remains visible in CARLOS.
```

</details>

<details>
<summary>Template: installation or maintenance procedure</summary>

```markdown
# Technical task title

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Explain the situation that calls for this procedure and what the operator and clinic need to agree on before it begins. Write so a junior technician can understand the first check.

## Before you begin

Explain tools, access, machine, working directory, and prerequisites. Describe the service impact, backup needs, and recovery preparation before any command that changes the system.

## Follow the procedure

1. Explain the purpose and effect of the step.
2. Supply the command and identify values the reader must replace.
3. Describe the expected output and what to do if the check fails.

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

Begin with the clinic behavior or developer question that makes this topic useful. Explain the result the reader is trying to understand or change.

## Before you begin

Link environment setup and required concepts.

## How it works

Explain the components and their responsibilities in prose. Add a small diagram only if it clarifies relationships; describe it in words too.

## Work through an example

Explain the code or change, its location, and expected behavior. Use a fictional clinic example when one helps.

## Verify your work

Give the relevant build or test steps and success criteria.

## Troubleshooting and next steps

Explain likely problems and link source references and related guides.
```

</details>

<details>
<summary>Template: screen explanation</summary>

```markdown
# Screen or work area

[Home](Home) / [Using CARLOS](Using-CARLOS)

Explain when someone opens this screen and what question it helps them answer.

## What you see

Describe the important areas in the order a reader is likely to scan them. Explain labels, statuses, and the patient context that should be checked before acting.

Add a `SCREENSHOT NEEDED` marker here. Describe one fictional screen with the labels or states to identify. Use another marker if a second state needs its own image.

## What to do from here

Link to the task guide for an action that needs its own sequence. Explain what happens when the screen is empty, filtered, or unavailable to this role.

## Related pages

Link nearby tasks and help.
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
