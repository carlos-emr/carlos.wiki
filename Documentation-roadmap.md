# Keep the manual current

[Home](Home) / [Contribute](Contributing-to-the-wiki) / [Validation record](Validation-record)

[Run the navigation review](Wiki-design-review) · [Capture a task](Developer-guide-screenshots) · [Check current results and open questions](Validation-record#current-results-and-open-questions)

## At release time

1. Compare the published tag with the [candidate source](Release-notes). If they differ, check the changed procedures and screenshots against the tag. Retain the old review identity until replacement evidence exists.
2. Check the published package inventory, digests, CLI pin and operator commands. Install a verified release on a fresh target and record any difference from [the demonstration build](Validation-record).
3. Compare the active property names and defaults with [the settings reference](Carlos-properties-reference). For each new setting identify who owns it, when it takes effect and how the clinic can verify it. Keep credentials and real destinations private.
4. Rehearse the [clinic exercises](Practice-clinic) using the roles that perform the work. Ask a second person to locate a saved record and describe the outstanding action without seeing the first person’s screen.
5. Update the [release notes](Release-notes), affected task pages, [illustrations](Screenshot-capture-queue) and validation record together. Keep existing page names available for clinic bookmarks.

## Checks that need a different environment

| Reviewer | Evidence to collect before expanding the claims |
| --- | --- |
| Package maintainer | Released artifacts and the complete Canadian address index. Check more than one province, ambiguous suggestions, units and manual entry. |
| Billing leads | Separate BC and Ontario installations. Use approved test channels and supplied test returns to reconcile one accepted, rejected and corrected claim in each. |
| Clinical lead | Confirm coverage, corrected results, confidential program visibility, alerts, amendments and handoffs with multiple ordinary accounts. |
| Integration lead | Verify each locally used feed, fax gateway, clinical network and delivery receipt against an authorized test endpoint. |
| Records lead | Transfer a representative sample with attachments and compare the receiving chart, signature rendering, corrections and open tasks. |
| Operations lead | Rehearse an upgrade and a complete offline recovery including documents, configuration and encryption material. Confirm the point to which work can be recovered. |

## When a change arrives between releases

Record the exact build, role, province and setting that produced the difference. Update the instruction that controls the action first, especially for sending, signing or deleting. Check cross-links from [Contents](Contents), the sidebar and the role overview. Preserve historical qualifications where the old result still matters to an upgrade.

[Writing guide](Writing-guide) · [Wiki design checks](Wiki-design-review) · [Report a problem](Help-and-support)
