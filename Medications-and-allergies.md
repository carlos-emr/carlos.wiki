# Review allergies and prepare a prescription

[Home](Home) / [Clinical staff](Clinical-staff) / [Renewals and reprints](Prescription-renewals)

Confirm the patient in **each** prescribing window. Compare the chart with the history obtained by the clinician. An empty allergy list leaves the history unresolved. This page explains the software controls. The prescriber is responsible for the clinical decision and any independent checks.

## Record or correct an allergy

![Allergy profile with existing entries, amendment links and search categories](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/allergy.png)

*Review active entries, reaction descriptions and severity before adding or changing anything.*

1. In the eChart open **Allergies**. Review existing entries, including the allergen, reaction and timing, before adding another.
2. Search for the allergen and verify the selected product or class. For an appropriate custom entry, type a description and choose **Custom Allergy**. Read the confirmation before continuing. A custom description may have limited automated checking.
3. Check the drug or non-drug classification, reaction, severity, onset, life stage and start date against the history. Enter only information you can support. Save and reopen the list.
4. To correct the entry, use its amendment action. Verify the replacement and check the archived original. Archiving alone removes an item from the active list. Review that consequence before confirming.

<details>
<summary>Show the Custom Allergy editor</summary>

![Custom Allergy form with fields for reaction, onset and severity](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/allergy-detail.png)

*This unsaved training example shows the fields. Check the exact substance and whether a coded entry exists before using custom text.*

</details>

### Interpret class shortcuts

| Shortcut | Stored class | Why it matters |
| --- | --- | --- |
| Penicillin | PENICILLINS (`J01C`) | May trigger a class alert even when a particular brand was never entered. |
| Sulfa | SULFONAMIDES (`J01E`) | This grouping includes trimethoprim. Review the documented substance and reaction. |

For some products CARLOS also checks ingredients using the exact drug identification number (DIN). A missing product, partial ingredient list or failed lookup can leave a check incomplete. A confirmed warning and **Not checked** can appear together. Review both and follow the clinic’s verification process before proceeding. [How shortcut checks work](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/rx-allergy-shortcuts.md)

## Prepare and check the prescription

![Prescription profile with drug search, pharmacy selector, ReRx column and medication history for an invented patient](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx.png)

*Check the medication list and selected pharmacy before starting a prescription. · Beta11 demo*

1. Open **Master Record → Prescriptions** or **+** beside **Prescriptions** in the eChart. Compare active, historical and staged items. For an existing item decide between [renewal and reprint](Prescription-renewals).
2. Search the drug reference. Check the product, strength, form and identity. If search fails, ask the operator about [DrugRef](Integrations-and-services). Check all warnings, including incomplete checks.
3. Review the directions, route, frequency and duration. Put monitoring instructions in a separate sentence. Spell out ambiguous abbreviations such as “OD”. Leave the directions field so the card can recalculate, then compare every calculated field with the intended order.
4. Check **dispensing quantity and unit** independently. A course expressed in drops does not determine a number of bottles. A manually entered amount may remain after the directions change. Recheck repeats, dates, prescriber and pharmacy on every card.
5. Inspect the final output for the correct patient, medication set and destination. Choose **Save Only** if the intention is to store without printing. Reopen the profile to confirm what was saved. Before repeating a print or fax, check the original job and coordinate with the person responsible for transmission.

## Review a discontinuation

Only an authorized clinician should act on a decision to discontinue a medication. In the correct profile, locate the exact entry before selecting **Discon**. Check the proposed reason, record the supporting comment and confirm only when appropriate. Reopen the profile to verify the change. Confirm separately that any patient and pharmacy communication required by the clinic has taken place.

<details>
<summary>Show the Discon confirmation dialog</summary>

![Discontinue dialog with the selected medication, reason, comment, Cancel and Discontinue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-discontinue.png)

*This example stops before confirmation. Check the medication and reason. Use Cancel to leave an unintended action.*

</details>

[Quantity examples](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/rx/prescribing-quantities.md) · [Fax delivery](Fax-setup-and-delivery) · [Chart corrections](Chart-corrections)
