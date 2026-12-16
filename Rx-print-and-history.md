# Check a prescription preview or an interrupted save

[Rx](Medications-and-allergies) / [Reprint](Prescription-renewals)

If the print window closes before you see the output, three places can help you tell what happened. Look at the saved profile, **Reprint**, and the fax queue if you used fax. Each records a different event.

## Where did the pharmacy on the preview come from?

Open the [preferred list](Preferred-pharmacies) and compare the first name and address with the pharmacy shown in Rx. The print preview can include the branch name, address and numbers. **Remove pharmacy info** hides those details on this printout. The patient’s saved list has its own **Remove from List** control.

![Pharmacy details next to the print preview and the Remove pharmacy info link](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-pharmacy-details-next-to-the-print-preview-and.png)

Preview again after changing **Additional Rx Notes**. Check the bottom of the page and the print area. A paper-size warning belongs to the output window. The entries on the profile are still there when you close it.

![Preview after removing the pharmacy block](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-preview-after-removing-the-pharmacy-block.png)

*The print preview has changed. Look in the preferred list separately if you want to check the patient’s stored selection.*

![Pharmacy details present again on the reprint](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-pharmacy-details-present-again-on-the-reprint.png)

## The Save button didn’t give me the usual response

| What you see | Where to look |
| --- | --- |
| CARLOS reports a failed save and the editor still contains the draft | Keep the window open. Read the error and compare the draft with the patient’s saved profile. |
| The connection dropped before confirmation | The server may have completed the save. Check the same patient’s profile before trying again. |
| The entry is saved but the preview disappeared | Look in **Reprint** for the original output. |
| A fax was requested | Open [Manage Faxes](Fax-setup-and-delivery) and match the attempt by time and destination. |

**Save Only** can leave a saved entry without a print operation. **Save And Print** requests both. A printer’s output tray and an external fax receipt are outside the prescription list.

![Reprint link with the saved entry visible in Rx](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-reprint-link-with-the-saved-entry-visible-in.png)

![Available history row after opening Reprint](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-available-history-row-after-opening-reprint.png)

[When the connection drops](Downtime-and-return-to-service) · [Rx timeline](Rx-favourites-and-timeline)
