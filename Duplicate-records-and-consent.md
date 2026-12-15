# Review possible duplicates and record consent

[Home](Home) / [Clinic administration](Clinic-administration) / [Registration](Patient-registration)

A search match, a merge and a consent choice are separate decisions. Do not create a second record to get around a restriction. Use a trained, authorised reviewer for suspected duplicates.

## Resolve a possible duplicate

1. Compare the identifiers in each Master Record against confirmed source information. Check the issuing authority, name history and date of birth. A shared family address or similar name is insufficient. Resolve inconsistent identifiers before proceeding.
2. Check for source charts already linked to a primary chart. The source record may be intentionally read-only. If the primary cannot be resolved, keep the records unchanged and request technical review.
3. Have the records lead review restrictions, assigned providers, outstanding appointments, unmatched reports, documents and billing on both records. Confirm which record should be primary. Preserve the decision and recovery plan in the approved private record.
4. In a training rehearsal use **Administration → Data Management → Merge Patient Records**. Search, select both verified records and select **Main Record** for the intended primary. Review the selection again before **Merge Selected Records**. Confirmation changes chart relationships.
5. Search again using each prior identifier. Verify the primary and read-only source links, access restrictions, clinical history and outstanding tasks. Escalate any missing material before further chart work. Reconcile with connected systems separately.

For an incorrect merge, stop editing and notify the records lead. **Search Merged Records** provides a review path. An unmerge is a separate controlled change. It cannot automatically decide where information entered after the merge belongs.

<details>
<summary>Show the administrative menu for a confirmed duplicate</summary>

![Data Management menu distinguishing Merge Patient Records from provider reassignment, import and export](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/data-menu.png)

*Only the authorized records lead should proceed with a confirmed merge. Similar names alone are insufficient.*

</details>

## Update one consent choice

Open **Master Record → Edit**. Identify the specific consent type and confirm the decision under local policy. **Opt In** records agreement, **Opt Out** records refusal or withdrawal, and **Clear** removes the recorded choice after confirmation. Unset and opted out have distinct meanings. Leave unrelated choices unchanged.

Choose **Update Record** and reopen the same record. Check the displayed state, date where provided and relevant history. If a validation message appears, verify the current saved values before re-entering the change. A preference for a phone number or an email address alone does not grant disclosure permission.

[Privacy and audit](Privacy-and-audit) · [Clinical corrections](Chart-corrections) · [Send a record](Patient-record-requests)
