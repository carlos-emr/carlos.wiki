# Two PDFs left on the source list. Only one came through.

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Records and operator access, a disposable receiver and two fictional source PDFs.

**Start on the receiving side.** Begin with the source inventory. Only open the destination chart after the rehearsal import is complete. [Sign in](Signing-in-and-navigation) only when the operator releases the system for the workstation check.

**Transfer rehearsal · records administrator and server operator.** The receiving system says **COMPLETE**. Jo’s chart has one imported PDF. Can both be true when the source inventory calls for two? Here’s where the second file went.

This example shows a deliberate discrepancy in an isolated BC beta 11 candidate, using a fictional OMD 5.2 XML package. The test deliberately left one attachment out **before** import. For a real discrepancy, pause the handoff and reconcile it with the sender. The exercise is safe to read without starting an import.

## 1 · Compare the two inventories

The source list had [a receipt](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Desk-receipt-print.pdf) and [a copy request](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Copy-request.pdf). The source XML embedded both. The handoff XML contained only the receipt. In these two particular files each media element was on its own line, so a line count makes the difference easy to see. A general transfer needs an inventory by patient, document and content hash.

![Two PDFs, two embedded items at the source, one in the handoff and the two source SHA-256 values](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdinventory.png)

Both XML files passed the shipped schema. Look at the last line for the validation result. The namespace warnings appeared on both. A schema check can tell you the structure is allowed even when a whole item is absent.

![The schema check ending with handoff.xml validates](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdvalid.png)

## 2 · Read the dry run as a plan

The operator ran the [packaged import command](CDS-import-and-reconciliation) with the registered training source, the **omd-5.2** profile and **--dry-run** in a separate maintenance environment. We recorded the final JSON line from each command in a local log. The log names below are our own.

![Dry run showing one source patient, four planned units and zero committed units](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cddry.png)

Read **sourcePatients**, **expectedUnits** and **committedUnits** separately. This file had one patient and four planned units. A unit is a piece of import work. Four units do not mean four documents.

## 3 · What did the receiver accept?

Only the isolated test proceeded with a known gap. Execution produced a new run ID. The result said **COMPLETE**, with four committed units and none pending. The result included a warning about an unmatched fictional primary provider name. We checked that separately from the attachment count.

![Execution result with a different run ID, four committed units and zero pending](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdrun.png)

At the end of the same result we checked **reportsDelivered**, **cleanupComplete**, **cleanComplete** and **maintenanceReleaseState**. The last value was **RELEASED**. Keep the event log, error log, receipt and unit report with the run ID in approved storage.

![Final fields in the run result including report delivery and maintenance release](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdexit.png)

[The web page](CDS-import-and-reconciliation) has its own run and report controls. This import used the command line. Afterward we turned off new import admission on the training system.

![The receiving system’s Demographic CDS Import page after admission was closed](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdintro.png)

## 4 · Open the receiving chart

On the receiving system we found **EXAMPLE-ROBIN, Jo**. The new local demographic number is **3001**. Numbers on two systems need not match. Use the run’s patient mapping.

![Receiving Master Record with the CDS source fields link and local chart number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdmaster.png)

Choose **Documents**. This list has a single row called **Imported report**. The date area says **Unknown time**. Open the description instead of guessing from the filename or date.

![Receiving document list with one imported report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdlist.png)

![Imported report row with CDS and the source time notice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdrow.png)

The PDF shows **East desk**, **E-21** and **Practice desk**. Those are the receipt details. The second expected attachment was a different file, the copy request.

![Imported PDF opened on the receiving system](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdpdf.png)

## 5 · Verify the file and record the exception

The test traced document **22** to demographic **3001**. The receiver held one imported PDF. We compared its bytes and SHA-256 with the source receipt. The digest begins `4a968ba3`. The wildcard in the picture was specific to a disposable folder with just one such file. A real comparison must identify the exact document first.

![The document link, equal bytes and matching receipt digest on the receiving host](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-transfer-inventory-cdmatch.png)

| Expected file | In handoff | In receiving chart | Finding |
| --- | --- | --- | --- |
| Receipt E-21 | Yes | Yes | Bytes match |
| Copy request | No | No | Missing before import |

The import finished the work it received. The **transfer remains incomplete**. Preserve both inventories, record the discrepancy, and have the sender account for the missing file before deciding on any further run. A successful status lookup or a second upload cannot establish that a missing source file was included.

[Import a CDS transfer and reconcile the charts](CDS-import-and-reconciliation) · [Export a CDS package and confirm receipt](CDS-export-and-handoff) · [Data import and export](Data-import-and-export)

## Check the result and finish

Keep the missing item on the comparison sheet. A completed job alone doesn’t reconcile the transfer.

[Workstation checks](Workstation-checks)
