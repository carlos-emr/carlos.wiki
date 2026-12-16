# Where did that measurement go?

[Home](Home) / [Measurements and Preventions](Preventive-care-and-measurements) / [eChart](Patient-chart-and-encounters)

The number you’ve just entered can show up in three places. Here’s the same fictional entry in the Vitals window, the encounter editor and the history table. The values and instructions visible in this training chart are sample data.

## In the Vitals window

Open **+** beside **Measurements**, then **Input Groups → Vitals**. The type, measuring instruction, value, observation date and comments run across the row. We used the comment “Demo entry” to make the row easy to spot later.

![Vitals entry screen with a fictional value and Demo entry in the Comments box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measurement-before.png)

*The observation date belongs to this row. Other measurements have their own date boxes.*

## In the encounter editor

When we clicked **Submit**, CARLOS returned to the chart and inserted a line in the open editor. The encounter still has its own [save and sign buttons](Patient-chart-and-encounters).

![The value copied into the open encounter editor after submitting the Vitals window](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/entered-vitals.png)

*Look at the first line of the editor in the centre of the screen.*

## Back in Vitals

Reopen **Vitals**. There’s a **Last value** line under the input row, even though the box for a new entry is empty. Look all the way across to the tiny clock on the right.

![Reopened Vitals group with Last value, the saved comment and a black clock at the end of the row](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/measurement-last.png)

*Click the clock to open Detail Results for that measurement type.*

![Detail Results with the type, provider, measuring instruction, data, comment, observation date and date entered](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/bp-history.png)

*The Demo entry comment identifies the same row in the history table.*

**Observation Date** is the date in the input row. **Date Entered** records when CARLOS received the entry. They happen to match in this example. The controls beneath the table include **Print Page**, **Close** and **Plot**. The checkbox at the far right sits under **Delete**.

Missing a row from the input screen? The [clinic’s measurement groups](Measurement-groups) determine which fields appear together.

## More illustrated guides

- [See dated measurements on a graph](Measurement-plots)
- [Create a field for a measurement group](Custom-measurement-types)

## Related displays

- [Look at one result across dates](Cumulative-results)
- [Add two cards to a personal Health Tracker and take one away](Demo-tracker)
- [Why is a value in history missing from my flowsheet?](Tip-missing-measurement)
