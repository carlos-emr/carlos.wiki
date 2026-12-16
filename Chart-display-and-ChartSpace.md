# Personalise the eChart and try ChartSpace

[Home](Home) / [Clinical staff](Clinical-staff) / [Patient chart](Patient-chart-and-encounters)

Two clinicians can see different layouts for the same patient. Open **Edit your personal setting** on the schedule and choose **Preferences → eChart**. Change one option, save it and reopen the chart to check the effect. Your own display choices follow you when you open another provider's appointment.

![Provider eChart preferences with document folders, date of birth and phone display settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prefs-chart.png)

*These options affect your own chart view. See [other personal preferences](Personal-preferences) for schedule, consultation and print settings.*

## Find a missing item

| What changed | What to check |
| --- | --- |
| The header shows age instead of birth date | Check **Display Date of Birth**. Hovering over the displayed value reveals the alternative. Open the Master Record from the patient's name to check the source. |
| The phone number differs from the one you expected | A preferred number marked with a trailing asterisk takes priority. Otherwise check the cell phone preference and the available home and cell numbers. Check contact permissions before making a call. |
| A click starts a call | The click-to-dial option sends a `tel:` link to the workstation's calling application. Confirm its handling of extensions on a test number before relying on it. |
| There are fewer documents than expected | Expand each document type and **Other documents** when folders are enabled. The flat view sorts by observation date with undated entries last. A display preference cannot grant access. |
| Family doctor and referring doctor differ | Check the Health Care Team's family doctor contact and the Master Record referral doctor. They describe different relationships. |
| Notes look formatted here but plain in output | When the clinic enables note formatting, the viewer can display headings and lists. Printouts and CDS exports retain the typed marks. Check the actual output. |
| Ocean is missing | Both the personal display setting and the clinic configuration matter. Ask the administrator to check the integration before changing patient data. |

<details>
<summary>Show the ChartSpace preferences farther down the eChart section</summary>

![Open Charts in ChartSpace, hover settings, layout selector and Open the template editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/chart-options.png)

*Check the opening preference and the layout separately. Open the template editor uses a made-up patient.*

</details>

## Open the preview for one provider

![ChartSpace preview with a patient header, clinical boxes and central encounter editor](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/chartspace.png)

*The chart header identifies the active layout. · Beta11 demo*

1. Finish your active note first. Select **Open Charts in ChartSpace (Preview)**, save and open a chart from the schedule. Check the patient and appointment context.
2. Read the layout name at the top. A count such as **6 of 18** means more rows are available. Hover to expand, use the count if hover expansion is off, or move keyboard focus into the box.
3. Read summaries in the boxes. Use the embedded encounter editor for writing, saving and signing a note. Verify the saved note before switching views.
4. Choose **Open legacy eChart** to return to the familiar view for this encounter. For future charts, change the personal opening preference back. A chart opened from a message, a split chart or a note attachment can still use the regular eChart.

## Try a layout before keeping it

![ChartSpace layout editor with sample data choices, Add a widget, Save for every chart and Discard changes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/layout.png)

*The layout editor uses a sample patient. · Beta11 demo*

- **For this chart** choose **Edit layout**. Move one box or select **Add a widget**, for example **Latest result**. Check that the preview says **this chart only, not saved**. Use **Discard changes** to return or **Save for every chart** to make this your personal layout.
- **For your own charts** open **Preferences → eChart → Open the template editor**. Try **No data**, **Some data** and **Lots of data**. Use **More boxes** for hidden sections. This editor saves as you work. Wait for **Layout saved** before **Done**.
- **To follow the clinic again** choose **Reset my layout** only if you intend to remove your personal customisation. Then choose **Clinic default** in Preferences. A provider with a custom layout or their own preset may see no change after a clinic-wide update.

![Add a widget dialog in the sample ChartSpace layout, showing widget, column, title and test selection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/widgets.png)

*Choose the widget and column, check the selected item, then inspect the preview before saving a layout for every chart.*

[Layout, widget and import settings](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/chartspace/configuration.md)

> **Before changing layouts** — Choosing a different layout in Preferences replaces your customised ChartSpace arrangement. Saving the existing choice retains it. Review the current arrangement before switching between Family practice, Eye care, Cardiology and the clinic default.

Administrators set the default under **Administration → eChart → eChart Display Settings**. The presentation called “legacy eChart” here still uses the modern note store. Operators must preserve that store during [upgrades](Upgrades-and-migration).

[Chart note locks](Note-locks-and-recovery) · [Documents and faxes](Documents-and-faxes) · [Chart corrections](Chart-corrections)

## More illustrated guides

- [Which preference changes this screen?](Provider-preferences-reference)
- [Why does my chart look different from my colleague’s?](Tip-different-chart)
