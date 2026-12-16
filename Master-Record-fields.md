# What goes where on the Master Record?

[Patient search](Patient-registration) / [Master Record](Master-Record-and-addresses)

Click **M** beside the patient’s name. If you don’t see the heading you expect, try **Show all fields** first. **Edit** opens the input fields. The headings available depend on your province, features and account.

## Name and identification

| Fields | Where the distinction matters |
| --- | --- |
| Last, first and middle names, title | The stored name can take up several boxes. Check the surname field when a name search misses. |
| Name used and pronouns | The displayed name can differ from the other name fields. |
| Date of birth and age | Date of birth is the stored date. Age is displayed relative to that date. |
| Sex and gender | Separate fields can appear on the same record. |
| Official and spoken language | Separate choices can be visible. They describe the record and don’t change the interface language. |
| Demographic number | CARLOS’s identifier for this record. You can use it in Patient Search. |
| Chart number | A separate clinic identifier. It can be empty even on a saved record. |

![Name Used, pronouns and language below the name fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-name-used-pronouns-and-language-below-the-name.png)

## Contact information

The mailing and residential addresses each have their own street, city, province, country and postal fields. **Phone (H)** and **Phone (W)** have separate extensions. **Cell** is another number. **Preferred** and the phone comment describe how the numbers are displayed. **History** beside a field opens its [previous entries](Patient-contact-and-follow-up).

An email address, a newsletter choice and electronic communication consent are separate fields. [Consent](Duplicate-records-and-consent) shows how to recognize an unselected option. [Manage Contacts](Contacts-and-care-team) opens a separate list of people.

![Mailing and residential address rows with separate address lookups](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-mailing-and-residential-address-rows-with-separate-address.png)

![Phone extensions, preferred contact choices, phone comment and email](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-phone-extensions-preferred-contact-choices-phone-comment-and.png)

## Health insurance and providers

**HIN** holds the health number. Version, health card type, effective date and renewal date can appear alongside it. A number in **Chart No** won’t fill **HIN**. Province-specific identifiers depend on configuration.

**Internal Providers** can include the responsible provider, nurse, midwife or resident. The referring doctor and referring number have their own fields. A family doctor in **Health Care Team** and the referring doctor can appear in different [eChart panels](Chart-display-and-ChartSpace).

![Birth date and sex next to the separate insurance section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-birth-date-and-sex-next-to-the-separate.png)

![Internal Providers and the two referring doctor fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-internal-providers-and-the-two-referring-doctor-fields.png)

## Clinic status and other sections

**Patient Status** affects how you find the record. **Roster Status** has enrolment fields and its own dates. **Date Joined**, **End Date** and the paper chart archive indicator describe different events. [See the dates together](Patient-status-and-enrolment).

![Contact consent controls and the waiting list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-contact-consent-controls-and-the-waiting-list.png)

Where enabled, waiting list fields hold a list name, note and referral date. **Special Information**, alerts, notes and custom fields belong to the Master Record. Encounter entries have their own [editor and revisions](Chart-corrections).

**Update Record** saves the editor. Reopen **M** to see the display version. [Print / Labels](Print-labels-and-envelopes) opens separate output choices.

![Health Care Team row with the provider selector](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-health-care-team-row-with-the-provider-selector.png)

![Alerts and notes near the bottom of the editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-alerts-and-notes-near-the-bottom-of-the.png)

## Check a change

- [Use a card reader in patient search and registration](Health-card-reader)
- [Look up activity on a single Master Record](Chart-audit-view)
- [Reassign charts to another provider by last name](Update-patient-provider)

## Follow the fields from top to bottom

On **M**, choose **Show all fields** if a field seems to be missing. Jo’s record has entries where Ari’s is still blank.

![Jo’s field labels and populated values with Show all fields active](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-fields-jofields.png)

![The expanded display on the newly registered practice record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-fields-arifields.png)

**Edit** turns the entries into a form. The top holds names and contact information. Continue down for the other sections. You don’t have to save to look around.

![The top of the Master Record editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-fields-changetop.png)

![The same form farther down the page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-fields-changemiddle.png)

![The end of the editor with Update Record and the output controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-master-record-fields-changeend.png)

**Back** and **Update Record** do different jobs. If you changed anything you intend to keep, choose **Update Record** and reopen the record to check it. [See the extension and address history](Demo-contact-history).
