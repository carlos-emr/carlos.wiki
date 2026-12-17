# Who receives a result?

[Home](Home) / [Clinic administration](Clinic-administration) / [Results](Laboratory-results-and-reports)

**Two people see different queues.** [Follow the same entry across two logins](Demo-forwarded-item).

Why can the same report appear in two Inboxes? CARLOS can link an incoming report to the provider named on it and to the patient’s **Most Responsible Provider** (MRP). The clinic setting, the incoming identifiers and the patient match all affect the recipient list.

## Trace a missing result

1. Open the [Inbox filters](Laboratory-results-and-reports) and look at the date range and the report version.
2. Compare the ordering or delivered-to provider with the **MRP** on the Master Record. A blank, unknown or inactive MRP cannot receive automatic routing.
3. Unassigned labs and unclaimed hospital reports have separate lists.
4. Open the recipient list. **Send to MRP** is available for individual items with either clinic setting.

<details>
<summary>Show the forwarding rules reached from Inbox</summary>

![Lab Report Forwarding Rules with current status, recipients and the incoming report status setting](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/forwarding.png)

*Current Forwarding Rules shows the receiving provider and status setting.*

</details>

## Configure the clinic rule

Expand **Labs/Inbox** in Administration. The links for forwarding, provider linking and adding a queue are in the same short list.

![Labs and Inbox menu with Lab Forwarding Rules, Provider Linking Rules, Lab Display Settings and Add New Queue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-admin-inbox-menu.png)

**Administration → Labs/Inbox → Provider Linking Rules** affects the whole clinic. **Save** stores the switch setting. Reopening the page shows the current value. The rule leaves previously received results where they are.

![Provider Linking Rules showing the clinic switch for also routing results to the MRP](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/linking.png)

*The switch is off in this example. · Beta11 demo*

| Case | Off (default) | On |
| --- | --- | --- |
| Incoming HL7 with matched orderer and patient | Matched provider(s) | Also the active MRP if different |
| No orderer matches an HL7 upload | Active MRP if available, otherwise unassigned | Same fallback |
| Staff match a lab to a patient | Changes the patient link | Also routes each version to the eligible MRP and clears unassigned routing on assignment |
| Staff assign a hospital report (HRM) to a patient | Changes the patient link | Also applies MRP routing and HRM forwarding rules when eligible |
| Scanned or uploaded eDocument | Follow the document workflow | Unchanged |

If the MRP is already a recipient, automatic linking skips the duplicate. Each version of a report has its own recipient information.

![Labs and Inbox menu with separate forwarding, provider linking and display settings](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/labs-menu.png)

*Use the control that matches the issue. Forwarding rules and provider linking rules have different effects.*

## Where are the Inbox queues?

Open **Administration → Labs/Inbox → Add New Queue**. Despite the name, it also lists the queues already set up. In our installation there’s just one, called **default**. The text box and **Add** button create a new queue name.

![Add New Inbox Queue showing the name field, Add button and the existing default queue](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/queue-list.png)

*You can read the existing names without adding anything. Provider forwarding has its own settings above.*

## When one feed repeatedly misses a doctor

Check which identifier that source supplies. MEDITECH and ExcellerisON use the college number, IHAPOI uses the HSO number and ordinary HL7 matching uses the OHIP number. Ask the interface administrator to verify the mapping with a fictional test message. Do not substitute one number for another just to force a match.

[Find a tickler](Follow-up-and-team-coverage) · [Document intake](Documents-and-faxes) · [Routing specification](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/provider-linking-rules.md)

[Check the recipient separately from the patient assignment](Demo-document-handoff).
