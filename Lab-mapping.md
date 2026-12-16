# Find and change a measurement mapping

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

A mapping connects an identifier and its source to a code. In the training example the source is **FLOWSHEET**. If two rows share a name, the identifier and lab type tell you which one you are changing.

## Look up the existing link

Open **Administration → System Management → Customize Measurements**. Choose **View Mapping** to start from a LOINC code. Read across the row to compare **MEAS**, the description and the source columns.

![Customize Measurements menu including View Mapping, Add and Remove/Remap](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm01.png)

![Code table with source columns and map links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-existing-code-mappings-and-the-map-links.png)

Choose **map** on an unassigned row to open **Map Unmapped Identifier Codes**. Choose the existing measurement and check the code before **Update Measurement Mapping**. The mapped row now shows the type in place of the map link.

![Unassigned code editor with the measurement selector](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-add-measurement-mapping-with-a-list-of-available.png)

![An existing measurement selected for the training code](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm10.png)

**Add New Loinc Code** opens a separate window for a code and description. The practice run added two fictional identifiers to demonstrate a change. Use the clinic's verified crosswalk for live data. The examples only show the controls.

![Add Loinc Code window with a fictional first code](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm04.png)

![Second example code with a different description](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm07.png)

## Start from the source instead

Open **Remove/Remap Measurement Mapping**. Search by name and compare **Identifier**, **Loinc Code**, **Name** and **Lab Type**. A shared description can appear under more than one lab type.

![Mapping table with source and identifier columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm12.png)

![Remap window for one FLOWSHEET identifier](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm13.png)

Choose **REMAP** for the exact row. Search for the replacement name, select the returned code, then choose **Remap Measurement**. Open the table again and compare the identifier with the new code. **DELETE** removes a link after confirmation.

![Search by name in the remap window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm14.png)

![Replacement code selected before Remap Measurement](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm16.png)

![Mapping table reopened after saving](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-lab-mapping-pm17.png)

This exercise verified the stored mapping. It didn't reprocess old results or test an external lab feed.

[Why is a value in history missing from my flowsheet?](Tip-missing-measurement) · [Create a field for a measurement group](Custom-measurement-types) · [Find a practice result three different ways](Demo-lab-views)
