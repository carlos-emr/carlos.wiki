# Wiki design review

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

**Review date:** 2026-09-27

**Scope:** Navigation, audience design, GitHub wiki features, and the starter documentation structure.

**On this page:** [Findings](#findings-and-changes) · [Outline improvements](#outline-improvements) · [Features](#github-features-and-how-we-use-them) · [Limits](#design-boundaries) · [Validation](#validation-and-publication-checks)

## Findings and changes

The initial structure had a home page, contents, sidebar, footer, and topic stubs. The next step was to make it easier to choose a section and to set a clear standard for beginner-friendly technical guides.

| Finding | Change |
| --- | --- |
| Several roles appeared at the same level, while running and developing shared one sidebar section. | Two main sections: **Using CARLOS** and **Technical documentation**. Technical material has distinct **Running CARLOS** and **Developing CARLOS** sections. |
| Technical overviews sent new readers to clinic sign-in material. | Each technical section now has its own learning path and prerequisites. |
| Junior technicians needed an explicit starting point. | Added Server basics and a standard for explaining commands, effects, success checks, failures, and recovery. |
| End-user pages could lead into technical detail without explanation. | Added audience labels and links back to each section. Marked links meant for technical support staff. |
| Shared information needed to remain easy to find. | Kept common help, glossary, release information, and task guides linked across relevant sections. |
| Future authors needed reusable patterns. | Added audience-specific templates, accessibility guidance, and a review checklist. |

The links below explain GitHub’s wiki features. The guides themselves will also need to be tried by the people who use them.

## Outline improvements

Both sections include walkthroughs, task instructions, reference material, and explanations. Each stub says which format is planned. Clinical walkthroughs follow the work as staff do it during a patient visit, including decisions, documentation, and handoffs.

### Gaps addressed

- **Complete workflows:** the patient-visit guide follows actual clinic work from booking through follow-up. The first-code-change guide covers a developer’s change from implementation to review.
- **Clinic preparation:** a guide covers setup, staff training, checks before live use, and who provides support.
- **Problems and outages:** staff can start with the problem they see. Clinic and technical teams share the guide to handling an outage.
- **Server work:** requirements, regular maintenance, configuration, and data transfers each have a place in the outline.

Keep shared tasks in one place and cross-link them. Verify capabilities against the relevant CARLOS release before documenting them. An outline for a data transfer or integration is not a promise that a given format or connection is supported.

## GitHub features and how we use them

| Feature | Use in this wiki |
| --- | --- |
| Custom sidebar and footer | Section menus and help links that appear throughout the wiki. See [GitHub’s sidebar and footer documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki). |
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

After publication, inspect the actual GitHub rendering for sidebar, footer, tables, template expansion, and Mermaid. Check narrow-screen layout, light and dark themes, and keyboard navigation. These checks need a browser; checking the Markdown files alone is not enough.

As guides are written, ask an office or clinical reader to try a clinic task and a junior technician to follow a technical walkthrough. Fix confusing terms and missing steps before marking the guide reviewed.

[Writing guide and templates](Writing-guide) · [Documentation roadmap](Documentation-roadmap)
