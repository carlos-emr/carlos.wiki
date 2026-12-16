# Capture a walkthrough readers can check

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

A useful pair of screenshots answers two questions. What did I click? What should I find when I come back?

## Pick a result that can be checked twice

For [the tickler exercise](Demo-tickler-file), we used a generated chart, an existing fictional receipt and two practice logins. The first screen shows a count and name. The second shows what the assignee could open.

![Selected attachment and the recipient access notice before saving the task](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-tickler-file-tk05.png)

![The actual receipt opened from the assignee’s task](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-tickler-file-tkfile.png)

Use an isolated instance. Keep external delivery off and create fictional names, files, messages and billing numbers. Do not take pictures of live records, sign-in secrets, administration credentials, configuration contents or browser traces.

## Capture after a visible event

In a local Playwright check, wait for a known label, row or document. This example assumes `page` is already the appropriate training window. Use a unique match so the capture fails if the wrong receipt opens.

```js
const receipt = page.getByRole('row').filter({
  hasText: 'Training receipt E-21'
})
await receipt.waitFor({ state: 'visible' })
await receipt.screenshot({ path: 'receipt-row.png' })
```

Keep an overview when the location matters. A row by itself is useful for reading a small field. In an embedded screen, select the correct frame first. For a print comparison label browser print styling separately from a downloaded or server-rendered PDF.

![The whole Document Manager with the patient banner and file list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-demo-receipt-check-edoc.png)

![The same receipt row at reading size](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/lesson-eform-to-documents-paperline.png)

## Publish the smallest useful sequence

1. Read every image at full size, including the browser edge, other rows, hover text and footer. Recapture with a clean fixture when needed.
2. Put the action and expected text in the guide. Use alt text that identifies the part of the screen the reader needs.
3. Record the province, role, revision, optional feature and result. A simulated queue, an intercepted request and a confirmed stored row support different claims.
4. Link the guide from its topic and [Contents](Contents). Add each new file once to [screenshots by task](Screenshot-capture-queue). Reuse an existing file for repeat appearances.
5. Check the published page in a narrow window and at increased zoom. Open the full image and every download. Check the older guide’s anchors as well.

## Test the navigation with readers

[Print the ten-task review](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Navigation-review.pdf). Start each trial at Home, let the reader choose the path and record where they hesitate. Reviewers can compare the previous revision with the new one. Automated link checks cannot measure comprehension.

<details>
<summary>See the facilitator sheet</summary>

![Ten reader tasks with fields for first click, elapsed time and wrong turns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-guide-screenshots-navigation-review.png)

</details>

[Contributing to the wiki](Contributing-to-the-wiki) · [Writing guide and page templates](Writing-guide) · [Review navigation, readability and images](Wiki-design-review)
