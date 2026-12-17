# See dated measurements on a graph

[Measurement history](Measurement-history) / [Group settings](Measurement-groups)

The little clock beside the last value opens the history for that measurement type. **Plot** sits below the results table. If you’re still looking at the input boxes, open the clock first.

## Try three dates

For this example we loaded three fictional rows into the training database. To follow along, open a chart that has three values for a numeric field. A [demo counter](Custom-measurement-types) works well. The example uses 2 on 1 December, 4 on 3 December and 3 on 10 December. The middle observation was entered last.

![A value, observation date and comment on the first demo counter entry](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-a-value-observation-date-and-comment-on-the.png)

Reopen the history and read **Data**, **Observation Date** and **Date Entered** together. The entry for 3 December can have the latest entry date even though it sits in the middle of the observation period.

![The middle observation date entered after the other two](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-middle-observation-date-entered-after-the-other.png)

![A populated last-value row with the clock at the far right](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-a-populated-last-value-row-with-the-clock.png)

## Open Plot

Click **Plot**. Find the earliest date and the last date on the horizontal axis. The example has two days between the first two observations and seven between the next two. Compare the positions on the graph with those dates. The vertical axis uses the values from the selected type.

![The three observations with dates and Plot below the table](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-three-observations-with-dates-and-plot-below.png)

*The table starts with 10 December. The graph starts with 1 December.*

![CARLOS graph with 2 on December 1, 4 on December 3 and 3 on December 10](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-carlos-graph-with-2-on-december-1-4.png)

## The graph is blank or doesn’t open

Go back to **Detail Results**. Look for saved rows for the same type and measuring instruction. An empty history can have no Plot control. A field that stores text or multiple parts may render differently from a numeric value.

If CARLOS reports **The measurement save could not be confirmed**, check the history before entering the value again. The demo showed this message on a separate attempt to save the custom counter. We found no new row from that attempt. [See how we checked the graph](Validation-record#training-examples-and-limits).\n\nThe checkbox in the rightmost **Delete** column belongs to deletion. You don’t need to tick it to open a graph. **Print Page** belongs to the results window.

![The measurement save could not be confirmed message above the input row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-the-measurement-save-could-not-be-confirmed-message.png)

[Display groups](Measurement-groups) · [Print Notes](Patient-record-requests)

## Did the new count reach history?

We repeated the entry on the same fictional **Training** group with the original three examples still present. The code is **ZDC**. Here the number **5** is a practice counter.

![Count 5, Practice count and the observation date in the Training form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-countbefore.png)

After **Submit** the window closed. We reopened the group. **Last Value** now showed the new entry. Use the little clock to open **Detail Results**.

![Training group reopened with the new value below the input row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-countafter.png)

Compare the number and the comment. The list now has **four** rows. The new observation date was December 14 and the entry date was December 17. That’s why the two dates need their own columns.

![Detail Results with the new Practice count above the three original rows](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/task11-countrows.png)

The saved row was also present in the training database. We didn’t reproduce the earlier unconfirmed message on this attempt. If it appears, check the history before trying again.
