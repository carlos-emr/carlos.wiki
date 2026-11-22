# Medications, prescriptions, and allergies

[Home](Home) / [Using CARLOS](Using-CARLOS) / [Clinical staff and doctors](Clinical-staff)

CARLOS shows the recorded medication and allergy information in the patient chart and provides a separate prescription editor. The editor can search a drug reference and display directions, pharmacy, and alerts. Those are tools for documenting a decision made by the clinician; the software does not decide what treatment to prescribe.

## Read the recorded information

Open the patient chart’s medication and allergy areas. The list shows what has been recorded, including entries that may have a reaction or other detail. An empty allergy area shows that no entry is displayed there; it does not establish a clinical history. Open an item to see its stored details and, where your role permits, the edit controls.

<img width="1310" height="349" alt="CA_Rx" src="https://github.com/user-attachments/assets/1ceacf55-8285-4877-9a4c-de48789f2366" />


## Use the prescription editor

The drug search lists available reference entries. Once a drug is selected, the editor exposes fields for strength, form, dose, route, frequency, quantity, directions, prescriber, and pharmacy as supported by the setup. CARLOS may display interaction or other alerts beside the entry. Save the completed record to see it in the chart; a renewal or a new prescription has its own saved entry.

<img width="1315" height="315" alt="CA_RxStaged" src="https://github.com/user-attachments/assets/8f05e711-0976-4f83-aa68-d0ae1c725287" />

## Check the saved and delivery states
<img width="1123" height="726" alt="CA_RxPreviewPrint" src="https://github.com/user-attachments/assets/6c2da0e4-b63c-4f6b-8eca-3f9cf4e7b7fe" />
Printing or faxing can follow saving, depending on clinic configuration. The prescribing view can show that a fax was queued; its eventual delivery is checked in **Manage Faxes** by someone with fax-status permission. The saved prescription remains in the chart regardless of the fax result. If drug search is empty, technical staff can check the [drug-reference service](Integrations-and-services).

> **SCREENSHOT NEEDED — CL-RX-STATUS:** Show the saved fictional prescription in the chart and the queued-fax indication in the prescribing view. Use a separate **Manage Faxes** crop from an authorized account if showing eventual delivery status.

## Related pages

[Patient charts and encounter notes](Patient-chart-and-encounters)

**For your technical support team:** [Integrations and services](Integrations-and-services).
