# What connects a field to its saved value?

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

The word **Desk** appears on the page. Where does **West desk** go when you click Save? Compare the small section below with the [Desk slip source](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-slip.html).

```html
<label for="routeDesk">Desk</label>
<input type="text" id="routeDesk" name="routeDesk">
```

| Part | Job in this example |
| --- | --- |
| Desk | Visible caption. You can change the caption without renaming the saved field. |
| `for="routeDesk"` | Connects the label to the control with that ID. |
| `id="routeDesk"` | Identifies the control on this page. Give each element its own ID. |
| `name="routeDesk"` | Identifies the submitted value. The history fields refer to this name. |
| `oscarDB` | Optional instruction to supply an initial value when CARLOS opens the template. |

![Label, saved desk and reference on the reopened first copy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-field-names-westdetails.png)

## Make the second copy read the first

The next input has its own name, **previous**. Its initial value comes from **routeDesk** in the most recent saved copy.

```html
<input type="text" id="previous" name="previous" oscarDB="e$last#routeDesk">
```

Click **Add eForm** and open a fresh **Desk slip**. On the first chart the last saved desk appears under **Previous desk**. The new **Desk** is empty. If you change the field name on a later version, test what older copies supply before replacing the library template.

![New copy with an empty Desk and West desk in both history fields](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-field-names-slipbopen.png)

[Fill an eForm field from the chart](eForm-automatic-fields) · [Bring a value over from a different eForm](eForm-linked-values) · [Track down a blank or unexpected field](eForm-troubleshooting)
