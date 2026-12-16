# Bring a value over from a different eForm

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

The practice receipt needs the most recent desk and reference. You can bring both over without typing them again.

## Check the name at each end

Upload [desk-receipt.html](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-receipt.html) as **Desk receipt**. Keep the source template named **Desk slip**. The reference on the receipt uses this line.

```html
<input type="text" id="linkedRef" name="linkedRef"
       oscarDB="e$last#reference" eform$name="Desk slip">
```

**linkedRef** is the receiving field. **reference** is the saved field on the slip. **Desk slip** is the library name of the source. The name on disk and the subject typed at the bottom of a completed form serve different purposes.

![Desk receipt selected for upload with its own library name](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-linked-values-selectreceipt.png)

![The two linked templates and the counter in the same library](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-workshop-libreceipt.png)

## Compare two saved slips

On Jo’s practice record, save **W-17** on one slip and **E-21** on a second. Start a new receipt from **Add eForm**. The latest saved slip supplies **East desk** and **E-21**. Opening the older W-17 entry to read it won’t make it the newest.

![Both slip subjects in Current eForms](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-linked-values-slipcsaved.png)

![The template list with Desk receipt available](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-linked-values-readpick.png)

![East desk and E-21 supplied on a new receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-linked-values-readopen.png)

If the fields stay blank, check the patient banner, template name and source field names. Try a fresh receipt after saving the slip. An already open window may still contain the previous values.

[What connects a field to its saved value?](eForm-field-names) · [Follow a reference from a blank slip to a filed PDF](Demo-desk-slips) · [File an eForm as a chart document](eForm-to-documents)
