# Wiki design review

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

**Reviewed:** 2026-09-28 · **Documentation baseline:** `release/2026.08` at `4d4f29b`

The site now gives clinic readers a route through their work and technical readers separate routes for running and developing CARLOS. The topic guides explain controls, saved states, common exceptions, and where related records appear. Every guide can be reached from [Contents](Contents); the sidebar groups direct links without hiding the main overviews, contents, or help.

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

The guides were written from the 2026.08 source, its maintained operator documentation, and its browser workflow checks. They were not tested in a running application during this pass. Screen labels, role differences, and local service behavior still need the live review listed in the [roadmap](Documentation-roadmap). The editorial review replaced catalogue-like openings with connected prose. A later pass clarified the boundary between explaining CARLOS and prescribing clinic policy: coverage, patient contact, and other care processes are described through the screens and records they may use, without assigning duties or setting timelines. Technical pages explain commands and their effects without assuming an experienced operator.

The remaining editorial check belongs with the live review: have office, clinical, and junior technical readers use the relevant screens, read unclear passages aloud, and correct the descriptions against what they saw. Do not mark a page screen-reviewed until its text and images match the exact CARLOS build.
