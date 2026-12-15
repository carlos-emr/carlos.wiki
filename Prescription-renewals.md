# Review a renewal, a reprint or an uncertain prescription save

[Home](Home) / [Clinical staff](Clinical-staff) / [Medications and allergies](Medications-and-allergies)

This guide explains the prescribing screen for authorised clinicians. Identify whether the request is for a new prescription, a renewal, an existing copy or confirmation of delivery before selecting a control.

## Work from the current patient profile

1. Choose **Search → Master Record → Prescriptions** or **+** beside **Prescriptions** in the eChart. Confirm the patient in this window, including when returning from another chart or pharmacy lookup.
2. Review the active and historical entries, allergy details, existing pending work and recent outputs. Check the original instructions and any no-substitution direction. A hidden summary item can still have a medication history.
3. For selected renewals, tick the intended **ReRx** boxes. Compare the selected count and names with the request. **Cancel** clears the pending selection. **Stage Medications** brings it into the editor.
4. **Represcribe Long Term Meds** builds a set from current long-term entries. Review every staged card and any omissions individually. Never infer from inclusion that the prescription is still appropriate.
5. Verify product and formulation, instructions, quantity, repeats, dates, prescriber, restrictions and destination against the authorised decision. Check any warnings and acknowledge incomplete reference checks through the clinic's clinical process.
6. Use **Save Only** for a record without print output, or the appropriate output action. Reopen the profile and compare the saved entry with the decision. Check for an existing entry before retrying an interrupted save.

![Prescription profile with one ReRx box selected and the Stage Medications confirmation panel](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-select.png)

*Confirm the selected count and medicine names. Cancel clears this selection. Stage Medications brings the selection into the editor.*

![Medication staged in the editor above the existing profile with allergy review messages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-stage.png)

*The example contains unresolved allergy warnings. Stop and review them before proceeding. Staging alone does not issue a prescription.*

## Resolve common ambiguities

| What you see | What to check |
| --- | --- |
| Interaction service unavailable | A renewal can proceed to a screen without a complete reference result. Treat the check as incomplete and follow the clinic's independent verification procedure. |
| **Not checked** alongside an allergy | Product identification or ingredient coverage may be incomplete. Review the original allergy and reaction. An absent alert cannot establish safety. |
| Request for another copy | Locate the original in **Reprint** and inspect the prior print count or preview. Check patient, script, date and pharmacy before authorising a copy. **ReRx** starts a prescribing workflow. |
| Print preview with an old pharmacy | Recheck the pharmacy in this particular output and the current profile. Stop before sending to an unconfirmed destination. |
| Patient reports no fax | Match the original job in [Manage Faxes](Fax-setup-and-delivery). Coordinate a single response with the prescriber and authorised queue reviewer. |

<details>
<summary>Show the Reprint history</summary>

![Reprint view with a list of previously generated prescription entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-reprint.png)

*Check the original issue date and contents before choosing an item. A request for a new authorization needs a separate clinical review.*

</details>

The medication profile, encounter text, print history and fax receipt answer different questions. A pasted note cannot substitute for a saved prescription. For uncertain results record the outstanding action and who will reconcile it.

[Medication and allergy records](Medications-and-allergies) · [DrugRef](Integrations-and-services) · [Team coverage](Follow-up-and-team-coverage)
