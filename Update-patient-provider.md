# Reassign charts to another provider by last name

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

**Administration → Data Management → Update Patient Provider** changes a group of records in one submission. Practise in a disposable clinic. Before a live change, keep an authorized list of the affected records and the original assignments.

![Update Patient Provider in Data Management](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa02.png)

![Separate sections for Most Responsible Provider, Resident and other assignments](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa03.png)

## Read one section at a time

In **Most Responsible Provider (MRP)**, use **replace Provider** for the current name and **With** for the new name. The next two boxes set the first and last initials of the last-name range. Use **Update** in this same section.

![Original provider chosen in the MRP section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa04.png)

![Replacement selected above the last-name limits](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa05.png)

![A through E ready for the first training check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa07.png)

## Check the count

Our three test names all started with F. Using **A** through **E** changed none. Using **F** through **F** changed three. The operation writes the change when you submit it. Don't use a live submission to estimate the number of matches.

![Provider screen after the range with no matching training names](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa08.png)

![Both limits set to F on the MRP change](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa12.png)

![Return to the provider screen after the F range](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa13.png)

## Check a second field separately

**Resident** has its own pair of providers, range and **Update**. A change there affected the resident field independently. **No Provider** clears the assignment. Open sample Master Records to check the new values and one outside the range to check the boundary.

![Selection in the separate Resident section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa15.png)

![Reversed provider selection during the practice check](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-update-patient-provider-pa20.png)

In this isolated test reversing the MRP selection restored the three assignments. On a working system the receiving provider may already have names in that range. Compare individual records with the saved list before correcting anything.

[Count charts by assigned provider](Report-provider-list) · [What goes where on the Master Record?](Master-Record-fields) · [Clinic administration](Clinic-administration)

[Check one record’s MRP and Enrolled To first](Demo-provider-columns).
