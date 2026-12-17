# Two numbers on the Master Record, one result in Search

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**[Sign in](Your-first-day#sign-in) to a [practice clinic](Practice-setup).** Use a resettable training copy. An authorized administrator prepared this example. These pictures use fictional records on the Ontario beta 11 candidate.

Why does a search return one name when you remember two numbers? Follow **3233** and **3234** through the two searches. A shared name or birthday alone is never enough to decide that two records belong together.

## Before the link

In **Administration → Data Management → Merge Patient Records**, search for the fictional surname. Both rows have selection controls. The training records have the first names **Primary** and **Duplicate**.

![Both training records selected with Primary 3233 as Main Record](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchpick.png)

**Merge Selected Records** changes how the records open. For this demonstration an administrator linked **3234** to the main record **3233** on a disposable copy. You can check the rest of the example using the pictures. Leave real records unchanged.

## Follow the number instead of the name

Repeat the administration search. **Duplicate** still appears, but it can no longer be picked as another main record. Follow its number link.

![Two names still listed with selection controls only on the main row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchdetails.png)

Look at the top of the Master Record. It opens **Primary** and shows **#3233, #3234** together. The message beside them points to the linked source charts. When looking for older history, check which source number you opened. A single search result doesn’t establish that every entry moved to the first number.

![Master Record with both numbers and the message about linked source charts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchhead.png)

Return to the day sheet and choose **Search**. Use the same surname. The ordinary search has one result, **3233**.

![Day sheet search returning only the main demographic number](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchsearch.png)

## What can the administrator see?

Back in the merge window, **Search Merged Records** finds **3234**. Compare the number with the Master Record header before doing anything else.

![Duplicate 3234 listed in Search Merged Records above UnMerge Selected Records](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchundo.png)

In this disposable pair the administrator used **UnMerge Selected Records**. Repeating the ordinary merge search showed that both records could again be selected independently. This comparison established the link state only. Any later entries still require separate review.

![Both rows again have main record and selection controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-matchafter.png)

[Compare the two administration searches](Duplicate-records-and-consent) · [Search by demographic number](Search-criteria)

[Return to the schedule](Tip-back-to-schedule) · [Log out](Your-first-day#log-out) · [Choose another demo](Guided-demos)
