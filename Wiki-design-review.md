# Wiki design review

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

**Review date:** 2026-09-27

**Scope:** Navigation, audience design, GitHub wiki features, and the starter documentation structure.

**On this page:** [Findings](#findings-and-changes) · [Outline improvements](#outline-improvements) · [Features](#github-features-and-how-we-use-them) · [Limits](#design-boundaries) · [Validation](#validation-and-publication-checks)

## Findings and changes

The initial structure had a home page, contents, sidebar, footer, and topic stubs. It needed a clearer audience hierarchy and stronger guidance for writing approachable technical procedures.

| Finding | Change |
| --- | --- |
| Several roles appeared at the same level, while running and developing shared one sidebar section. | Two audience entrances: **Using CARLOS** and **Technical documentation**. Technical material has distinct **Running CARLOS** and **Developing CARLOS** sections. |
| Technical overviews sent new readers to clinic sign-in material. | Each technical section now has its own learning path and prerequisites. |
| Junior technicians needed an explicit starting point. | Added Server basics and a standard for explaining commands, effects, success checks, failures, and recovery. |
| End-user pages could lead into technical detail without explanation. | Added audience labels and breadcrumbs; labelled technical handoffs on shared workflow pages. |
| Shared information needed to remain easy to find. | Kept common help, glossary, release information, and task guides linked across relevant sections. |
| Future authors needed reusable patterns. | Added audience-specific templates, accessibility guidance, and a review checklist. |

These are design decisions for this wiki. The GitHub sources below establish platform support; they do not certify the usability of the finished guides.

## Outline improvements

The outline provides learning paths, focused task guides, reference material, and explanations within the two audience sections. Each stub identifies its planned format.

### Gaps addressed

- **Learning:** a patient visit and a first code change connect individual tasks into a complete example.
- **Clinic preparation:** a launch outline connects configuration, training, validation, and support responsibilities.
- **Problem handling:** common application problems have a plain-language entry point; interruption coordination is shared with the technical team.
- **Operations:** requirements, routine maintenance, server configuration, and data transfers have explicit homes.

Keep shared tasks in one place and cross-link them. Verify capabilities against the relevant CARLOS release before documenting them. An outline for a data transfer or integration is not a promise that a given format or connection is supported.

## GitHub features and how we use them

| Feature | Use in this wiki |
| --- | --- |
| Custom sidebar and footer | Persistent audience menus and shared help links, using GitHub’s special files. See [GitHub’s sidebar and footer documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki). |
| Headings and section links | Hierarchical headings, explicit “On this page” links on longer pages, and return links. See [section-link syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links). |
| Tables and task lists | Compact comparisons and editorial checklists. They support the text without turning long procedures into wide tables. |
| Collapsible sections | Optional author templates in the [writing guide](Writing-guide). Main navigation and essential instructions stay visible. See [GitHub’s collapsed-section documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections). |
| Fenced code blocks | Language-labelled examples in templates; command and output conventions for future technical guides. See [GitHub’s code-block documentation](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks). |
| Mermaid diagrams | A documentation lifecycle diagram in the [roadmap](Documentation-roadmap), with equivalent text. Future diagrams should explain real workflows or component relationships. [GitHub explicitly supports diagrams in wikis](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). |
| Images and linked resources | Authoring guidance for accessible screenshots and printable resources. Actual application images will accompany verified walkthroughs. See [editing wiki content](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content). |
| Revision history | Maintainers can inspect and compare page edits using [wiki history](https://docs.github.com/en/communities/documenting-your-project-with-wikis/viewing-a-wikis-history-of-changes). Guide verification dates remain explicit. |

## Design boundaries

Use features when they improve a reader’s task. Maps, mathematical notation, 3D models, and decorative badges have no current role in these starter guides.

Use ordinary links for references: [GitHub does not support footnotes in wikis](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#footnotes). Use readable labelled blockquotes for status and cautions; this design does not depend on GitHub-specific alert styling.

Keep the layout in native wiki markup. Custom scripts, CSS themes, and simulated tabs are not part of this design. The visible contents and page links provide navigation without depending on a particular search or outline control.

The topic pages remain stubs. The templates define what completed guides must deliver; they do not imply that application steps have already been tested.

## Validation and publication checks

Local checks cover page and section links, contents coverage, reachability from Home, heading structure, whitespace, and balanced code fences and collapsible sections. Source-file references are checked against the neighbouring CARLOS checkout.

After publication, inspect the actual GitHub rendering for sidebar, footer, tables, template expansion, and Mermaid. Check narrow-screen layout, light and dark themes, and keyboard navigation. Local source checks cannot establish these visual and interaction results.

As guides are written, ask an office or clinical reader to try a clinic task and a junior technician to follow a technical walkthrough. Record confusing terms and missing prerequisites before marking the guide reviewed.

[Writing guide and templates](Writing-guide) · [Documentation roadmap](Documentation-roadmap)
