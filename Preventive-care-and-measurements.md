# Record vitals, immunizations and other preventive care

[Home](Home) / [Clinical staff](Clinical-staff) / [Patient chart](Patient-chart-and-encounters)

Use **Measurements** for structured observations and **Preventions** for a preventive event or its outcome. The distinction affects trends, reminder lists and reporting. Check patient identity, source and actual observation date before entry.

## Enter a group of measurements

1. Choose **+** beside **Measurements** in the eChart. Open **Input Groups → Vitals**, or the group your clinic has configured.
2. Read the units and any measurement instructions. Enter the observed values, date and relevant comment. Leave an unavailable measurement unrecorded. A placeholder zero can produce a misleading trend.
3. Choose **Submit**. The group window can insert a summary into an open encounter. Check the text and save the encounter separately.
4. Reopen the group and choose the clock beside the previous value to check history. Compare date, value, units and provider. Review the trend against the observations it represents. A missing numeric result cannot establish that a value lies in range.

If the wrong units or type appear, stop before entering a conversion. Ask the clinic administrator to check **Customize Measurements**, including the active group and map. For a correction, preserve the original context and use the authorised correction process.

## Record a preventive event

1. Open **Preventions** from the chart and review existing entries for the same event, including externally completed events.
2. Choose the intended item. If the popup offers no controls for an unrecognized type, ask the clinic lead to confirm the configuration before continuing. For an immunization use **Pick vaccine brand/generic** when appropriate. Check the exact product and dose unit. Record the documented status and date.
3. For an administered vaccine, complete the applicable lot, site and other fields from the source record. For **Completed externally**, review the outside provider and date. Record a refusal or ineligibility with its own status. Keep a pending result distinguishable from a completed review.
4. Save once. Reopen the event in history to confirm its date, status, source and any follow-up. If a clinician has set an individual reminder, check **Set Next Date** and inspect the refreshed recommendations.

![Preventions view with a list of event types beside a patient timeline and reminder flags](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prevention.png)

*Review the recorded dates and status behind each reminder. · Beta11 demo*

## A registry submission is uncertain

If the Ontario registry workflow explicitly reports that nothing was sent, resolve the ONE ID sign-in and review the same submission again. If the submission is **pending** after a timeout or gateway error, ask the responsible team to reconcile with the registry. Beta 11 has no screen to resolve this uncertain state. Avoid creating a duplicate event or attempting another submission.

[Recall and annual review](Recall-and-annual-review) · [Reporting](Reporting-and-data-quality) · [Charts and notes](Patient-chart-and-encounters)
