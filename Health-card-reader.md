# Use a card reader in patient search and registration

[Home](Home) / [All topics](Contents) / [Front desk](Office-staff)

The Ontario training example uses simulated reader input and a fictional card. Your reader and province can change what you see.

## Search without editing the record

Open **Search** from the schedule. With the cursor in the search field, a recognized card swipe supplies the health number. In the training browser CARLOS also picked up a swipe with no field selected on the search page.

![Patient Search before the training card input](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw01.png)

![Result returned for the simulated health number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw03.png)

![Same chart found by a swipe with no search field selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw06.png)

Compare the returned record with the person you intended to find. Searching alone leaves the saved card details unchanged.

## Review a change

Open **Master Record → Edit → Swipe Card**. Use the reader in the waiting window. Choose **Validate** and read the message at the top.

![Master Record editor with the Swipe Card control](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw07.png)

![Parsed card details with separate version, effective date, renewal date and validation result](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw10.png)

Our result says **Valid health number format. Coverage has not been verified.** This check describes the input. It gives no assurance of current eligibility. An additional **Validate** beside the HIN in the editor depends on online health card validation being configured.

## What gets saved?

Cancelling the confirmation leaves the original form unchanged. **Confirm** copies the parsed information into the open form. Compare the fields again. **Update Record** saves the edit. Reopen the record to see the stored version and dates.

![Updated fields in the editor before Update Record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw12.png)

![The saved Master Record after the simulated swipe](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-health-card-reader-hsw13.png)

[What goes where on the Master Record?](Master-Record-fields) · [Find, register or update a patient](Patient-registration) · [Find possible duplicates and the consent fields](Duplicate-records-and-consent)

[Compare the local card fields and menus on Ontario and BC records](Clinic-screen-differences).
