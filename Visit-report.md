# Read the two sets of columns on a Visit Report

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

The **Visit Report** has two sets of visit types. You can see the same transaction counted in both. Adding those sets together will give a misleading total.

## Find the provider

Open **Administration → Reports → Visit Report**. If the name isn't in **Provider**, check **Manage Visit Report Providers**.

![Visit Report with a link to manage the available providers](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv44.png)

![Provider group list in the management window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv45.png)

Saving that window replaces the list with the selected rows. Keep every group that should remain. In this test we selected the training group and saved. The original report reloaded with its provider available.

![Training group checked before saving the list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv46.png)

![Report pane after returning from provider management](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv47.png)

## Run a short range

Select **Visit Report**, choose the provider, set **Service Date Begin** and **Service Date End**, then click **Create Report**. The first example uses a single service date and starts at zero.

![Date picker in the Visit Report selection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv49.png)

![Initial report with zeroes in both groups](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv50.png)

Now compare the same date with two test billing rows included. Read **Clinic** through **Home** on the left for the creator, then **Clinic** through **Home** again for the appointment provider.

![Two counts on the creator side and one on the appointment provider side](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-visit-report-rv53.png)

In this example both rows had the same creator. Only one had the selected appointment provider. A third, deleted billing row contributed nothing. To count bookings on the schedule, start with [the day sheet](Day-sheet-report).

[Export a Provider Service Report by month](Provider-service-report) · [Read the Age-Sex Report and check one age band](Age-Sex-report) · [Find an Ontario invoice, payment or statement](Ontario-billing-reports)
