# Wiki design review

[Home](Home) / [Contributing to the wiki](Contributing-to-the-wiki)

**Review date:** 2026-09-27

**Scope:** Navigation, audience design, GitHub wiki features, and the starter documentation structure.

**On this page:** [Findings](#findings-and-changes) · [Comparison](#comparison-with-other-documentation) · [Features](#github-features-and-how-we-use-them) · [Limits](#design-boundaries) · [Validation](#validation-and-publication-checks)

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

## Comparison with other documentation

The outline was also compared with official EMR and software documentation on 2026-09-27. The following are adaptations for CARLOS; they are not claims that CARLOS shares another system’s features or operating procedures.

| Source and observed pattern | Adaptation in this outline |
| --- | --- |
| [OpenEMR’s versioned user guide](https://www.open-emr.org/wiki/index.php/OpenEMR_7.0.3_Users_Guide) links new-user walkthroughs, encounter workflows, individual tasks, and version-specific material. | Added a fictional patient-visit tutorial alongside the role guides. Keep verified version and configuration visible on completed guides. |
| [Bahmni’s implementer guide](https://bahmni.atlassian.net/wiki/spaces/BAH/pages/2392073) separates implementation planning, configuration, administration, and troubleshooting, and points to a distinct user guide. | Added clinic launch preparation and an operator sequence covering preparation, installation, ongoing operation, and configuration lookup. Its older guidance is used as a structural example only. |
| [OpenMRS documentation](https://openmrs.atlassian.net/wiki/spaces/docs/overview) offers user/admin, implementer, and developer material, with newcomer and support routes. | Retained the two CARLOS audiences, with clearly separated operating and developing sections inside Technical documentation. Shared help stays reachable from both. |
| [GitLab’s topic types](https://docs.gitlab.com/development/documentation/topic_types/) distinguish concepts, tasks, reference, and troubleshooting; its [tutorial guidance](https://docs.gitlab.com/development/documentation/topic_types/tutorial/) describes complete working examples. | Added planned-format labels, symptom-led help, and a first-code-change tutorial. Broad topics will grow into focused guides when verified content is available. |
| [Diátaxis](https://diataxis.fr/) distinguishes tutorials, how-to guides, reference, and explanation according to reader needs. | Added guide-type guidance for authors and learning, task, reference, and explanation routes within the existing audience structure. |

### Gaps addressed

- **Learning:** a patient visit and a first code change connect individual tasks into a complete example.
- **Clinic preparation:** a launch outline connects configuration, training, validation, and support responsibilities.
- **Problem handling:** common application problems have a plain-language entry point; interruption coordination is shared with the technical team.
- **Operations:** requirements, routine maintenance, server configuration, and data transfers have explicit homes.

Keep shared tasks in one place and cross-link them. Do not copy other systems’ feature catalogues into CARLOS. In particular, an outline for a data transfer or integration is not a promise that a given format or connection is supported.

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
