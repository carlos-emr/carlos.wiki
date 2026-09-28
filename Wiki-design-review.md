# Wiki design review

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

**Reviewed:** 2026-09-28 · **Documentation baseline:** `release/2026.08` at `4d4f29b`

Clinic readers can begin with their work, while technical readers have separate routes for operating and developing CARLOS. [Contents](Contents) lists every guide. The sidebar keeps the main entry points visible and groups the longer topic lists.

## What the review found

| Reader need | How the site addresses it | Follow-up |
| --- | --- | --- |
| Find a tool while working | [Clinic workflows](Clinic-workflows), role overviews, and a brief [quick reference](Training-and-quick-reference) use everyday job names to locate CARLOS screens. | Ask office and clinical staff to find the relevant screens on a running system. |
| Understand a technical procedure | [Server basics](Server-basics) defines the environment; installation and maintenance guides state where commands run and how to check results. | Have a junior technician try the guides in a suitable environment. |
| Look up a detail | [Technical reference](Technical-reference) separates settings, commands, interfaces, and code topics from walkthroughs. | Confirm exact values against the installed build. |
| Find supporting material | The custom sidebar, [Contents](Contents), related links, breadcrumb links, and footer lead back to help and the two main sections. | Check navigation in a browser on a narrow screen and with a keyboard. |
| Follow the right kind of guide | The visit follows connected application screens; focused task guides explain one tool; reference pages explain fields, states, and settings. | Check these formats with people doing each kind of work. |
| Know what has been checked | Guides identify the 2026.08 baseline and mark screens awaiting a live review. The [capture queue](Screenshot-capture-queue) lists every requested image. | Add exact build and review date after verification. |

## GitHub wiki features

The wiki uses GitHub's [custom sidebar and footer](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki), headings and section links, tables where comparisons help, task lists for editorial checks, and [collapsible groups](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections) in the sidebar. The [writing guide](Writing-guide) includes expandable templates. A small Mermaid diagram in the architecture guide has an equivalent text description. The footer gives the [documentation license](License) on every page.

Expandable groups keep the sidebar readable as topics grow. Essential links stay visible, and the full contents page is an ordinary list. Screenshot requests sit beside the step or explanation they will support. Multi-screen work has separately coded views so a future capture can be checked and replaced one image at a time; the written procedure must work without an image.

## Accuracy and voice

The guides were checked against the 2026.08 source, its operator documentation, and its browser workflow checks. That review caught a misleading description of a single chart export: the eChart **Print Notes** dialog offers note choices and several additional chart sections, while documents and eForms are opened separately. It also clarified where fax status is visible and where the packaged backup reads its password. These are source checks, not a substitute for using a running installation. Screen labels, role differences, and local service behavior still need the live review in the [roadmap](Documentation-roadmap).

The language review removed repeated introductory formulas and duplicate instructions. Clinic guides describe what an Inbox, tickler, message, or chart entry can show during a workflow. They leave staffing, coverage arrangements, contact timing, and care decisions to the clinic. Technical guides explain where to run commands and what result to check.

The remaining editorial check belongs with the live review: have office, clinical, and junior technical readers use the relevant screens, read unclear passages aloud, and correct the descriptions against what they saw. Do not mark a page screen-reviewed until its text and images match the exact CARLOS build.
