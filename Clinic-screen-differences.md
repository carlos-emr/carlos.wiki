# Why is my Billing link called something else?

[Home](Home) / [All topics](Contents) / [Front desk](Office-staff)

A colleague says “open Billing History” and you have **Invoice List**. Check which clinic you signed into before you start looking for another menu.

We opened two different practice databases on the same CARLOS build. We used the same fictional name in each. Notice the different numbers beside **Master Record**.

| Where to look | Ontario copy | BC copy |
|---|---|---|
| Top left of the Master Record | #3017 | #3090 |
| First link under Billing | Billing History | Invoice List |
| Shared link under Billing | Create Invoice | Create Invoice |
| Edit → Health Insurance → Health Card Type | ON-Ontario | BC-British Columbia |
| Administration → Billing | Invoice Reports and Payment Received Report | Accounting Reports and Edit Invoices |
| Administration → Reports | Visit Report visible | Visit Report absent from this list |
| Both Reports menus | Patient List by Appointment Time | Patient List by Appointment Time |

These are observations from the two installations. Access, local settings and the record itself can change what you see.

## Start with the same window

[Sign in](Your-first-day#sign-in), use **Search** and open the Master Record. Read the **Billing** section below **Appointment History**. First, Ontario.

![Ontario Master Record with Billing History above Create Invoice](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-ontrecord.png)

Now BC. The name matches but the record number and first billing link differ.

![BC Master Record with Invoice List under Billing](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bctrecord.png)

## What changed with another login?

We repeated the comparison with a second login carrying the **doctor** role alone. The first login also had administration access. On the second login the Ontario record still offered **Billing History**.

![The Ontario practice record opened under the second role](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-onrolefile.png)

On the BC record the second login still saw **Invoice List**.

![Invoice List remains in the BC record with the second login](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bcrolefile.png)

Both accounts could open **Appointment History**. Each history belongs to that clinic’s own record. If your link is missing, give support the clinic, language, window title and the exact link you expected. Keep using your own login.

![Second Ontario login with one row in Appointment History](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-onroleappts.png)

![Second BC login with an empty Appointment History for record 3090](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bcroleappts.png)

The BC example says **No data available in table**. That is a history window with no rows under the current filters. The link itself worked.

## Which card fields am I seeing?

Under **Edit**, scroll past Contact Information to **Health Insurance**. The type belongs to this record. You can read it without saving a change.

![Health Card Type on the Ontario training record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-ontcard.png)

![Health Card Type on the BC training record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bctcard.png)

**Ver** has its own box beside **Health Ins. #**. The date boxes are farther right.

![Effective Date and Renew Date at the right edge of the section](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-whodate.png)

A value in a field or a visible button tells you what the form displays. Neither establishes eligibility. [Read the local card entry guide](Health-card-reader) for the input controls. Close the editor without saving.

## Compare the administration lists

If you have access, expand **Billing**. Look for the report name before opening a form.

![Ontario Billing menu with Invoice Reports and Payment Received Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-ontbill.png)

![BC Billing menu with Accounting Reports and Edit Invoices](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bctbill.png)

For a list of appointments, open **Reports** instead. Find **Patient List by Appointment Time** in both pictures. Its neighbours differ.

![Reports in Ontario with Visit Report below Age-Sex Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-ontrep.png)

![Reports in BC with Patient List by Appointment Time below Age-Sex Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-clinic-screen-differences-bctrep.png)

[Whose name is on this booking?](Demo-provider-columns) · [Use a card reader in patient search and registration](Health-card-reader) · [Start in the billing window your installation has](Billing-by-province) · [A provider, a sign-in and a role for the same person](Staff-account-map)
