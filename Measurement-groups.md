# Which fields appear together in Vitals?

[Home](Home) / [Clinic administration](Clinic-administration) / [Measurement history](Measurement-history)

Look at the Vitals window in the eChart and you’ll see a short list of fields. Where did that list come from? Open **Administration → System Management → Customize Measurements**. The group tells CARLOS which measurement types to show together.

![Customize Measurements with links for groups, types, mappings, measuring instructions and styles](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measure-settings.png)

*For a list that’s already on the chart, start with Edit Measurement Group.*

## Open an existing group

Choose **Edit Measurement Group**. Select **Vitals** in the drop-down list, then click **Modify Measurement Types**.

![Select Measurement Group with Vitals selected and Modify Measurement Types below](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/group-selector.png)

*Style and decision support have separate buttons. The Delete button on this screen applies to the group.*

**All Types** is the long list on the left. **Vitals** is the short list on the right. In the training clinic we found Oxygen Saturation, BP, Heart Rate, RR and Temp on the right. [Compare the five rows in the chart](Measurement-history).

![Edit Measurement Group with available entries at the left and the five Vitals entries at the right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/group-options.png)

*Add works on the selection on the left. Delete below the right list removes the selected type from this group.*

## Find out what one field accepts

Go back to **Customize Measurements → View All Measurement Types**. Read across from the short code to **Display Name**, **Type Description**, **Measuring Instruction** and **Validation**. You can see why two rows with similar names might expect different formats.

![Measurement types with columns for names, instructions and validation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measure-kinds.png)

*This list is shared by groups. Its Delete column is separate from the membership controls in the previous picture.*

## Where do the other codes come from?

**View Mapping** shows the **MEAS** and **Loinc Code** columns, a description and columns for individual sources. It’s a useful place to look when the same item has a different name on an incoming report.

<details>
<summary>Show the mapping table</summary>

![Measurement mapping table showing LOINC codes, descriptions and source columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measure-map.png)

*The source columns depend on the installation.*

</details>

## Start a separate group

Choose **Add Measurement Group**. The first screen asks for a new group name and the style sheet. **Continue** moves on from this screen. Existing groups remain accessible through **Edit Measurement Group**.

![Define New Measurement Group with a name field, style sheet selector and Continue button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measure-create.png)

*If you want to see which fields are already in Vitals, use Edit Measurement Group.*

[Measurements in the eChart](Preventive-care-and-measurements) · [Clinic settings](Clinic-configuration) · [Inbox routing](Inbox-routing-and-coverage)

## More illustrated guides

- [Create a field for a measurement group](Custom-measurement-types)
- [See dated measurements on a graph](Measurement-plots)
