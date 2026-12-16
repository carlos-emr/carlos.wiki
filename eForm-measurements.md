# Show a dated measurement on an eForm

[Home](Home) / [All topics](Contents) / [eForm workshop](eForm-workshop)

[Desk counter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-counter.html) reads an invented measurement called **Demo count**. Use [the practice measurement type](Custom-measurement-types) with code **ZDC**. If the code is already in use at your clinic, keep the exercise in a separate training installation.

## Read three parts of the same entry

Upload the HTML as **Desk counter**. Each box has an independent field name. The tag after `m$` identifies the measurement code. The part after `#` says which piece to show.

| Box | Tag |
| --- | --- |
| Demo count | `m$ZDC#value` |
| Observed | `m$ZDC#dateObserved` |
| Comment | `m$ZDC#comments` |

![Desk counter HTML selected on the Upload tab](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-measurements-selectcounter.png)

![Desk counter in Add eForm after searching for Desk](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-build-a-small-eform-slipapick.png)

## A useful test for the date

Jo’s training history contains **2** observed on December 1, **3** on December 10 and **4** on December 3. The 4 was entered last. Open a new Desk counter on Jo’s chart.

![Desk counter displaying 3, December 10 and Training example](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-measurements-countopen.png)

The latest observation is December 10, so the box shows **3**. Compare that date with [the measurement history](Measurement-history). The comment reads **Training example**.

Now open a new copy on Ari’s chart. There is no ZDC entry there. The name changes and all three measurement boxes are blank. A blank field and a stored zero give different results. This example reads the chart and has no instruction to file an edited value back as a measurement.

![Ari’s chart name with all three measurement boxes blank](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-measurements-emptyopen.png)

[Create a field for a measurement group](Custom-measurement-types) · [Where did that measurement go?](Measurement-history) · [Track down a blank or unexpected field](eForm-troubleshooting)
