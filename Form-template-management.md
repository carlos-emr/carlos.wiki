# Maintain the eForm library

[Home](Home) / [Clinic administration](Clinic-administration) / [Complete a patient form](Forms-and-eForms)

Assign a clinic owner to each shared form. A change to the library can affect many future encounters. Retain an approved copy of the previous template, its assets and the instructions for returning to it. Manage [patient letters](Letters-and-templates) separately.

## Check access first

| Task | Relevant permission |
| --- | --- |
| List, open, preview or export a template | `_eform` read |
| Fill out and save a patient form | `_eform` write |
| Change library forms, groups or shared assets | `_admin.eform` write or `_admin` write |

Treat library authors as trusted administrators. Preloading an existing template in the visual editor also needs read access. A clinician who only fills in forms should not need library management privileges.

## Review an update in training

![Manage eForms library showing Upload and Import controls, role filter and a table of sample templates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/forms.png)

*The library lists shared templates. · Beta11 demo*

1. Open **Administration → Forms/eForms → Manage eForms** and review the **eForm Library**. Search for the current form. Record its name, group, current version, owner and any linked images or assets. Export and retain the known working version.
2. Confirm where the replacement came from, what changed and which assets it shares with other forms. Have the authorized maintainer review the template. Choose **Import** for a packaged ZIP or **Upload** for an individual form in the training library. Check the name, role and shared assets after import.
3. Open the candidate through a fictional patient’s chart. Test an empty optional field, a long name and a multi-line address. Check provider information, dates, checkboxes, calculations and the signature area.
4. Save and reopen the entry. Inspect every PDF page, including headers and the final line. Reopen an older saved example and another form that uses a shared asset. Compare with their original output.
5. Have staff approve the result. Schedule the library change, verify it again from an ordinary staff account and record which version is now in use. If output changes unexpectedly, suspend use and assess affected patient documents with the records lead.

![Import tab in eForm Library with a ZIP file chooser and Import button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/import-form.png)

*Use Import for a reviewed ZIP package. The separate Upload tab accepts an individual form.*

<details>
<summary>Show the group membership editor</summary>

![eForm Groups showing a selected group and the list of templates it contains](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/group-forms.png)

*Choose the group on the left. Check its members on the right before using Add eForm.*

</details>

## A ZIP import fails

Check expanded sizes as well as the compressed download. The eForm importer allows up to **10,000 entries** including directories, **1 GiB expanded overall** and **256 MiB per entry**. Within those limits, a properties entry can be at most 16 MiB, a retained HTML entry 50 MiB and their combined expanded text 64 MiB. Ask the supplier to separate a large collection into complete smaller packages while preserving dependencies. Check the library before retrying.

These limits apply to eForm library imports. Patient [CDS transfers](CDS-import-and-reconciliation) have their own process.

[Library permissions](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/eform-library-privilege.md) · [Import limits](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/eform-zip-import-limits.md) · [Fax delivery](Fax-setup-and-delivery)

## More illustrated guides

- [Forms, templates and shortcuts](Customization-handbook)
- [Turn a blank PDF into an eForm](Import-a-blank-PDF)
- [Install a ZIP or update a library form](Install-and-update-eForms)
- [Try an older eForm on a CARLOS training chart](Test-an-imported-eForm)
- [Export an eForm package and test the import](eForm-package)

## Maintain a shared form

- [Build and test your first eForms](eForm-workshop)
- [Replace a template without losing track of older copies](eForm-library-maintenance)
- [Build a report table from completed eForms](eForm-reporting)
- [Change the choices under Appointment Instructions](Consult-instruction-list)
