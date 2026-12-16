# Find your way around Rx and Allergies

[Home](Home) / [eChart](Patient-chart-and-encounters) / [ReRx and Reprint](Prescription-renewals)

Click **Rx** beside a name on the schedule, **Prescriptions** in the Master Record or **+** beside **Prescriptions** in the eChart. The window has its own patient name and birth date at the top. That’s useful when you have more than one window open.

![Prescription profile with Drug Name, pharmacy selector, ReRx column and medication history](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx.png)

*Drug Name is at the top. The existing entries are in the table below.*

## How the search box works

Start typing in **Drug Name**. The list drops down over the profile. The choices below the field include **All**, **Brand**, **Ingredient** and **Natural**. If the search list never appears, the [DrugRef service](Integrations-and-services) is one place to check.

![Drug Name field with matching suggestions displayed over Jo’s empty profile](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-picks.png)

*The suggestions belong to the search box. The table underneath hasn’t changed.*

Use the up and down arrows to move through the list. The blue row is the current highlight. **Enter** selects the highlighted suggestion.

![A single suggestion highlighted in blue after pressing the down arrow](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-move.png)

*Moving the highlight leaves the search list open.*

What happens if you press **Tab**? In this example the list closed, the search field cleared and no editor card opened.

![Same profile after Tab closed the suggestion list without adding a card](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-leave.png)

*The empty profile is visible again.*

## What’s on an editor card?

A card has fields for instructions, quantity, repeats and dates. Leaving the instructions field can trigger a calculation. A manually typed quantity can remain after a change to the text. The [quantity calculation reference](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/rx/prescribing-quantity-calculation.md) explains which values CARLOS can fill in.

See [ReRx, staging and Reprint](Prescription-renewals) for a card beside the original profile and a look at the output controls.

## Where are the allergy details?

Open **Allergies** in the eChart. Existing entries appear with their amendment links. Search categories and **Custom Allergy** are on this screen too. An amendment keeps the previous entry in the archive. Archiving removes an entry from the active display.

![Allergy profile with existing entries, amendment links and search categories](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/allergy.png)

*The active list and the search area share one window.*

**Custom Allergy** uses free text. The editor also has fields for classification, reaction, severity, onset, life stage and start date. A custom description may have limited automated checking.

![Custom Allergy form showing classification, reaction, onset and severity fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/allergy-detail.png)

*The training example shows the editor before saving.*

### What do the two class shortcuts store?

| Shortcut | Class recorded by CARLOS |
| --- | --- |
| Penicillin | PENICILLINS (`J01C`) |
| Sulfa | SULFONAMIDES (`J01E`) |

CARLOS can match a stored class and also look up ingredients using the drug identification number (DIN). **Not checked** means a check is incomplete. You can see that message and a class warning on the same screen. [How CARLOS matches allergy shortcuts](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/rx-allergy-shortcuts.md)

## What opens when I click Discon?

**Discon** opens a confirmation window for the selected row. It displays the name, a reason selector and a comment field. **Cancel** closes the window. **Discontinue** confirms the change to the profile.

<details>
<summary>Show the Discon window</summary>

![Discontinue dialog with the name, reason, comment, Cancel and Discontinue controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/rx-discontinue.png)

*The screenshot stops at the confirmation window.*

</details>

[Print history](Prescription-renewals) · [Fax status](Fax-setup-and-delivery) · [Search keyboard checks](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/rx-search-keyboard-playwright-checks.js)

## More illustrated guides

- [Which pharmacy appears first in Rx?](Preferred-pharmacies)
- [Add a branch or change a pharmacy’s contact details](Pharmacy-directory)
- [Find Rx favourites and use the timeline](Rx-favourites-and-timeline)
- [Check a prescription preview or an interrupted save](Rx-print-and-history)

## A closer look at Rx

- [Put Rx favourites into groups](Rx-favourite-groups)
- [What does the asterisk on an Rx card open?](Rx-examples)
- [Switch views in the Rx profile and leave an action unfinished](Rx-profile-views)
