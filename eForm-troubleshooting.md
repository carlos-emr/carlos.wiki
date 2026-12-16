# Track down a blank or unexpected field

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

Start by identifying the window you’re looking at. A blank template, a new copy on a chart, an older saved entry and a filed PDF can each show something different.

| What you see | First thing to check |
| --- | --- |
| The chart name is empty | Open from **Add eForm** on a fictional chart and check the `patient_name` tag. |
| A name repeats on another chart | Inspect fixed text, defaults and the background image. Compare two new copies. |
| A measurement looks old | Compare **Observed** with the dated history. Check the measurement code. |
| A field from another form stays empty | Compare the exact library name, source field name and latest saved instance. |
| The subject is missing on the list | Find the subject beside **Save** in the bottom toolbar. |
| The page is there but the background is missing | Compare the exact image filename and capitalization with the [image library](eForm-images). |
| Screen and paper differ | Generate a PDF and check each page at its intended paper size. |

![Counter with the latest observed example value](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-measurements-countopen.png)

![Same counter on another chart with no saved observation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-measurements-emptyopen.png)

Here the name changes correctly and all three measurement fields become blank together. That’s a useful clue to check the second chart’s history before opening the template editor.

[Show a dated measurement on an eForm](eForm-measurements) · [Bring a value over from a different eForm](eForm-linked-values) · [My form looks right on screen. What about the PDF?](eForm-print-checks)
