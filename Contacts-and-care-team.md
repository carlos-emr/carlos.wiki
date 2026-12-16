# Add a contact to the Master Record

[Home](Home) / [Office staff](Office-staff) / [Master Record](Master-Record-and-addresses)

Where do you put a neighbour’s phone number? If you type it into **Phone (H)**, you’ve changed the patient’s own number. Open **Manage Contacts** instead. It gives the other person a row of their own.

## What the two Add links do

Open **Master Record → Manage Contacts**. You’ll see **Personal Contacts** and **Professional Contacts**, each with its own **[Add]** link. A new record can have two completely empty lists.

![Manage Contacts with separate Add links for personal and professional contacts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/contacts.png)

*The first Add link is for a personal contact. The second supplies a different list of roles.*

## Link an existing person

1. Choose **[Add]** under **Personal Contacts**. In the demonstration we chose **Neighbour** in the first drop-down and left the row active.
2. Choose **Internal** to look up an existing patient record. Click **Search** in that row.
3. Enter a name in the search window and click the matching row. The search window closes and CARLOS puts the name back in the contact editor.

![Patient search opened by the Internal contact lookup with one fictional match](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/contact-search.png)

*The small selector at the left returns this person to the open contact row.*

![Neighbour role with a selected internal contact, consent field, Active setting and SDM and EC boxes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/contact-picked.png)

*Role, contact permission and active status are separate fields. The small SDM and EC boxes belong to this relationship.*

4. Click **Submit**. Reopen the Master Record. In our example, **Neighbour** and the linked name now appear together. Open **Manage Contacts** again to see the saved settings.

![Updated Master Record displaying the linked Neighbour row under Health Care Team](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/contact-on-file.png)

*The person’s name appears beside the relationship. Jo’s own phone number is unchanged.*

<details>
<summary>Show the saved contact back in Manage Contacts</summary>

![Reopened contact editor showing the saved relationship and its Active and Internal values](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/edit-contacts.png)

*Cancel leaves the editor without submitting another change.*

</details>

## Look up a professional contact

Click the **[Add]** under **Professional Contacts**. Select a role. For example, **Referring Doctor** appears in the professional list. Where the external directory is enabled, choose **External** and select **Search**.

![A professional contact row with Referring Doctor, External and Search below a saved personal contact](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/pro-external.png)

*Search belongs to the row you’re editing. You can have both kinds of contacts in this window.*

![Search Professional Contacts with name and phone columns and the Add/Edit Professional Contact link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/pro-directory.png)

*This is the professional directory. An empty search result still shows the Add/Edit link.*

**Add/Edit Professional Contact** opens a directory form with separate last and first names, work phone and extension, fax, specialty and college or billing number. **Save** stores the directory entry. Return to the patient’s contact row to link it and **Submit** that relationship.

![Add Professional Contact editor with a fictional name, work number and separate specialty and billing fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/new-professional.png)

*This example shows the directory form before Save.*

## Why do I see a second Health Care Team control?

With the **Health Care Team** feature enabled, **Master Record → Edit** also offers a team section with a source selector, role and **Add**. This is on the main edit form. Changes there use **Update Record**. The smaller **Manage Contacts** window has its own **Submit** button.

![Edit Master Record showing the Health Care Team row, the Add button and Update Record below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/care-team.png)

*The surrounding Waiting List and Patient Notes sections help locate the team controls on a long record.*

[Change a phone number](Patient-contact-and-follow-up) · [Patient search](Patient-registration) · [Master Record fields](Master-Record-and-addresses)

## Does the record already have a contact?

A new record can have empty sections. On Ari’s record we selected the first **[Add]**. Even with an empty name, a complete row of choices appears.

![An empty personal-contact row with its own Search and contact options](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-contacts-and-care-team-peoplefirst.png)

Here is a row that was saved earlier in Jo’s record. The name and selected relationship came back when we reopened the page.

![A saved personal contact under Jo’s banner](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-contacts-and-care-team-ctlist.png)

[Compare both Add buttons and leave without submitting](Demo-contact-cancel).
