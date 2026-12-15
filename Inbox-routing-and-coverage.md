# Who receives a result?

[Home](Home) / [Clinic administration](Clinic-administration) / [Results](Laboratory-results-and-reports)

A locum orders a test for a patient whose usual doctor is away. The clinic must decide who reviews the result, who follows up and who checks for missed reports. CARLOS can put a copy in the usual doctor’s Inbox. The team still needs to agree on ownership.

## Trace a missing result

1. Confirm the patient, report date, sending system and whether a correction or newer version exists. Check the [Inbox filters and versions](Laboratory-results-and-reports).
2. Check the ordering or delivered-to provider and the patient’s **Most Responsible Provider** (MRP) in the Master Record. A blank, unknown or inactive MRP cannot receive automatic routing.
3. Have an authorized staff member check unassigned labs or unclaimed hospital reports. Resolve uncertain matches against the source before attaching a report. If a report is missing or time-sensitive, use the clinic’s escalation process while investigating.
4. Inspect the recipient list. **Send to MRP** is available for individual items with either clinic setting. Confirm the recipient and agree on one owner for contact and follow-up. Record the handoff in the appropriate task or chart.

<details>
<summary>Show the forwarding rules reached from Inbox</summary>

![Lab Report Forwarding Rules with current status, recipients and the incoming report status setting](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/forwarding.png)

*Read Current Forwarding Rules first. Check the receiving provider and incoming report status with the coverage team before making any change.*

</details>

## Configure the clinic rule

**Administration → Labs/Inbox → Provider Linking Rules** affects the whole clinic. Check the existing setting and discuss the extra workload with receiving clinicians. When approved, change the switch, choose **Save**, then reopen the page to confirm it. The setting does not reroute previously received results. Test these cases in training before changing it.

![Provider Linking Rules showing the clinic switch for also routing results to the MRP](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/linking.png)

*The switch is off in this example. · Beta11 demo*

| Case | Off (default) | On |
| --- | --- | --- |
| Incoming HL7 with matched orderer and patient | Matched provider(s) | Also the active MRP if different |
| No orderer matches an HL7 upload | Active MRP if available, otherwise unassigned | Same fallback |
| Staff match a lab to a patient | Changes the patient link | Also routes each version to the eligible MRP and clears unassigned routing on assignment |
| Staff assign a hospital report (HRM) to a patient | Changes the patient link | Also applies MRP routing and HRM forwarding rules when eligible |
| Scanned or uploaded eDocument | Follow the document workflow | Unchanged |

If the MRP is already a recipient, automatic linking does not add a second copy for that provider. After correcting a patient match, recheck the report versions and recipients. Escalate any wrong-patient disclosure to the privacy lead.

![Labs and Inbox menu with separate forwarding, provider linking and display settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/labs-menu.png)

*Use the control that matches the issue. Forwarding rules and provider linking rules have different effects.*

## When one feed repeatedly misses a doctor

Check which identifier that source supplies. MEDITECH and ExcellerisON use the college number, IHAPOI uses the HSO number and ordinary HL7 matching uses the OHIP number. Ask the interface administrator to verify the mapping with a fictional test message. Do not substitute one number for another just to force a match.

[Cover a colleague](Follow-up-and-team-coverage) · [Document intake](Documents-and-faxes) · [Routing specification](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/provider-linking-rules.md)
