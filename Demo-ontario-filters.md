# Two ways to check an empty Ontario invoice list

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

[Sign in](Your-first-day) to an [Ontario practice copy](Practice-setup) with billing report access. Choose a fictional record with no billing activity for the example dates. There is no need to create a bill.

## Begin with the person

Find the name in **Search**. Keep the local demographic number. Open **M → Billing History**.

![Jo’s Ontario Master Record with number 3017](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onpatient.png)

![Billing History with Jo’s name and zero entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onbilltop.png)

There’s no row here. Compare that with the report for the same number.

## Build the report

Open **Administration → Billing → Invoice Reports**. Start at the top. Check the type boxes and provider.

![The full invoice report screen with the query above the table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-oninvoice.png)

![The row of billing type boxes](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-ontypes.png)

Look at **Start** and **End**. Use the local demographic number in **Demographic**. A claim number and a service code have their own fields.

![Date and demographic filters on the practice report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-ondates.png)

Look lower down. **Payment Start** and **Payment End** are another pair of dates. Here the initial status was **Invoiced**.

![Payment dates, status choices and Create Report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onstatus.png)

We selected **All** in the status row and kept the practice number. Check the date range before choosing **Create Report**.

![Demographic number entered and the All status selected](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onlimit.png)

## Read the bottom line

![Empty result after running the practice report](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onzero.png)

![The table search and zero matching rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/learn11-demo-ontario-filters-onrows.png)

Read the count and the smaller **Search** field above the table. If that box contains text, clear it and check again. Here we still have zero rows. This tells us what these filters found. It doesn't establish the balance on an account. Leave the report without opening a correction.
[For an example with two billing numbers, open this practice return](Demo-ontario-return).

[Return to the day sheet](Tip-back-to-schedule) · [Log out](Your-first-day#log-out)

[Find an Ontario invoice, payment or statement](Ontario-billing-reports) · [Start in the billing window your installation has](Billing-by-province)
