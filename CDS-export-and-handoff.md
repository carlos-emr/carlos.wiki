# Export a CDS package and confirm receipt

[Home](Home) / [Running CARLOS](System-administration) / [Data transfer](Data-import-and-export)

Use **CDS Export** for the OntarioMD CDS 5.2 outbound profile (`omd-5.2`). It starts disabled. PCON is an inbound option only. Confirm the receiving system and disclosure authority before choosing the scope. Technical validation of the XML cannot certify the transfer or establish that every required fact is present.

## Set up the transfer

The operator and privacy lead should review recipient registration and certificate, sender identity, audit arrangements, protected storage and allowed categories. Verify current export permission, demographic and patient access, and read rights for **each** selected domain. Verify the exact clinical time zone and Java runtime for both browser and CLI jobs. The receiving team must demonstrate that it can open and authenticate a test delivery.

Use a fictional rehearsal including a merged record, an attachment, a historical prescription and an entry with an imprecise date. Confirm that both parties interpret each correctly. For imported charts, preserve the original state and keys required for re-export.

## Submit once

1. Open **CDS Export**. Choose the authorising provider and any applicable facility.
2. Choose an explicit list of patients or the primary provider roster. The roster includes every patient status, independent of enrolment. Compare the scope with the approved list before continuing.
3. Review categories and recipient. Demographics are always included. Confirm the audit arrangement and retain the generated submission key privately.
4. Submit once and record the job ID. If the response is lost, choose **Check submission** with the same key. A second request with changed scope needs its own review.

## Read the job correctly

- **Accepted** means the server retained a request. Closing the page or signing out leaves that job running.
- A progress bar can move while the processed count is still zero. Published counts appear when the package is ready. Reopen the original job to distinguish work in progress from a worker that stopped.
- If controls are stale or a resume result is uncertain, refresh the original job. Check any held patients against the selection. A diagnostic download contains evidence for review and cannot be sent as the clinical package.
- Proceed only at **Transfer package ready**, with complete reconciled counts and the expected artifact available. The download checks authority again.

## Close the handoff

Verify the recipient and approved secure transfer channel. Keep the protected receipt, job ID, counts and disposition of exceptions. Obtain confirmation that the intended recipient decrypted and opened the package, reconciled the inventory and verified representative documents. Follow the clinic's retention rules for working copies. If delivery is unclear, check receipt before producing a second disclosure.

[Operator procedures and recovery](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/cds-export-operator-guide.md) · [CDS import](CDS-import-and-reconciliation) · [Records requests](Patient-record-requests)
