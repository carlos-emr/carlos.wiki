# Create a field for a measurement group

[Measurement groups](Measurement-groups) / [Graph a history](Measurement-plots)

A row on a group form has a short code, a display name, an instruction and a validation rule. The group chooses which rows appear together. Let’s use an ordinary counter called “Demo count” to see how they fit.

## Find the available types

Go to **Administration → System Management → Customize Measurements → View All Measurement Types**. Look for the short code and the display name. If an existing row needs another instruction, **Add Measuring Instruction** starts from the display name. It lets you add the instruction and its validation.

![Customize Measurements with separate controls for types, groups and mapping](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-customize-measurements-with-separate-controls-for-types-groups.png)

![Existing measurement types with their instructions and validation rules](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-existing-measurement-types-with-their-instructions-and-validation.png)

## Add a training type

In an isolated training copy, open **Add Measurement Type**. Use a short unused code, for example `ZDC`. Enter “Demo count” as the display name, a description and “Count” for the measuring instruction. Pick a numeric validation rule that appears in your installation. The rule is a format check for the input box.

Save, then open **View All Measurement Types** to find the new entry. If CARLOS reports a duplicate, compare the short codes. A different display label alone may still refer to the same code.

![Demo count with the short code ZDC and a numeric rule](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-demo-count-with-the-short-code-zdc-and.png)

![Separate page for adding a measuring instruction](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-separate-page-for-adding-a-measuring-instruction.png)

## Make it appear in a group

Use **Add Measurement Group** for a separate training group. Type `Training` and select a style sheet if one is offered. Click **Continue**. Choose **Demo count** in **All Types** and click **Add**. The new group needs at least one member. In **Edit Measurement Group**, select the group, choose **Modify Measurement Types** and find “Demo count” on the left. **Add** puts it on the right.

![Training entered as the new group name](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-training-entered-as-the-new-group-name.png)

Open **Measurements → Input Groups** on a fictional chart. Look for the group name, the new row and its instruction. If the group opens with a different presentation, use **Modify Measurement Style** to see the selected layout.

![Demo count selected in the available types list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-demo-count-selected-in-the-available-types-list.png)

![Demo count listed as a member after Add](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-demo-count-listed-as-a-member-after-add.png)

## Connect an existing code

**View Mapping** lists source codes and descriptions. **Add Measurement Mapping** opens a search. **Remove/Remap Measurement Mapping** has separate **REMAP** and **DELETE** actions. The mapping affects which identifiers correspond to one another. It’s independent of adding a field to the right side of the group editor.

![Existing code mappings and the map links](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-existing-code-mappings-and-the-map-links.png)

![Add Measurement Mapping with a list of available codes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-add-measurement-mapping-with-a-list-of-available.png)

![Remap Identifier Code with an existing source code selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-remap-identifier-code-with-an-existing-source-code.png)

[Compare the two group lists](Measurement-groups) · [Find a saved value](Measurement-history)

## Connect a type to other screens

- [Find and change a measurement mapping](Lab-mapping)
- [Set up a flowsheet and see who gets each row](Flowsheet-settings)
- [Show a dated measurement on an eForm](eForm-measurements)
