# Find ticklers by message and assignee

[Home](Home) / [All topics](Contents) / [Report cookbook](Report-cookbook)

The word Practice is in the message field on Jo’s training task. Find it without adding the message text to the output.

[Download desk-09.xml](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/desk-09.xml) · [Install a training template](Report-cookbook#try-one-report)

Use **Desk 09 - Tickler matches** in the Template Library. The example is limited to the [two fictional records](Report-cookbook#which-records-are-included) and runs without typing any parameters.

![Desk 09 - Tickler matches in the Template Library with its description and Run Query](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-tickler-search-rep09run.png)

## Use the assignee to find the original

Our row shows **999998**, **December 23**, status **A** and one task. Open **Tickler**, choose the matching assignee, include that service date and compare the active list.

![Desk 09 - Tickler matches results with assignee and service_day and task_status and tasks](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-tickler-search-rep09out.png)

One row groups tasks with the same assignee, service day and stored status. The search uses the original task message. A phrase typed only in a later update can be absent here.

<details>
<summary>Check the definition used for this example</summary>

Choose **View Template XML** on the report’s opening screen. Compare the fields with the output above.

![Saved XML for Desk 09 - Tickler matches with its selection and output columns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-report-tickler-search-rep09xml.png)

</details>

[Send a message or assign a tickler](Messages-and-ticklers) · [Find a tickler, its attachments and its notes](Follow-up-and-team-coverage) · [How do I find yesterday’s completed ticklers?](Tip-completed-ticklers)
