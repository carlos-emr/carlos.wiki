# Capture a walkthrough readers can check

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

Show the control that starts the action and the result the reader can find after reopening.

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

## Find every guide using a screenshot

**[Download the screenshot review sheet (CSV)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Screenshot-review.csv)**. Each row describes one PNG. The page list covers inline uses. The [picture index](Screenshot-capture-queue) and offline collections are maintained separately.

Try a change to the province menu. Filter **Topic** for `Billing province`. Compare all three states. The Ontario view uses the original file name, while the two new choices have their own images.

![Ontario selected in the original province image](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/prompt-province.png)

![BC selected in the second province image](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-03b-province-bc.png)

![The other option selected in the third province image](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-installer-questions-prompt-03c-province-other.png)

1. Check **Source revision**, **Build**, **Role** and **Province**. Earlier images retain an earlier wiki reference when their exact capture details are unknown. Fill in missing evidence from the original session or recapture it.
2. Compare the **SHA-256** with the image under review. A changed digest identifies different bytes. It can't tell you whether the instructions are still correct.
3. Open every guide listed in **Inline pages**. Check the step before the image, its alternative text and the result below. Refresh the [installer PDF and ZIP](Installer-questions) as well if a dialog changed.
4. Record the build, role, province and observed result. Use the file history to compare earlier versions. Never change a candidate label just because the release number looks similar.

The sheet identifies the source and build when known. A matching file hash alone says nothing about the screen. **Earlier example** means the original capture context is retained. Check that control in your build before relying on its exact appearance. Open it as UTF-8 and keep revision and hash columns as text.

## Publish the smallest useful sequence

1. Read every image at full size, including the browser edge, other rows, hover text and footer. Recapture with a clean fixture when needed.
2. Put the action and expected text in the guide. Use alt text that identifies the part of the screen the reader needs.
3. Record the province, role, revision, optional feature and result. A simulated queue, an intercepted request and a confirmed stored row support different claims.
4. Link the guide from its topic and [Contents](Contents). Add each new file once to [screenshots by task](Screenshot-capture-queue). Reuse an existing file for repeat appearances.
5. Check the published page in a narrow window and at increased zoom. Open the full image and every download. Check the older guide’s anchors as well.

### Which earlier pictures come first?

Filter **Review result** for **Earlier example** and use **Inline pages** to find every place the picture appears. Start with screens where a different choice changes access, writes a record, takes a payment or changes a server.

**Earlier example (action inspected)** identifies the 65 pictures we examined first in the sign-in, account, registration, scheduling, billing, installation and upgrade guides. We checked the visible actions against the captions. The original capture details remain incomplete. The [migration checkpoints](Migrating-from-OSCAR19#the-short-route-through-an-import) use separate images from a documented candidate rehearsal.

When you confirm a picture on a new build, record the exact control and reopened result in the guide. Update the build and role in the sheet only when you can establish them. If the action changed, show the new screen and keep a link to the previous example wherever it explains a different outcome.

## Test the navigation with readers

[Print the ten-task review](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Navigation-review.pdf). Start each trial at Home, let the reader choose the path and record where they hesitate. Reviewers can compare the previous revision with the new one. Automated link checks cannot measure comprehension.

<details>
<summary>See the facilitator sheet</summary>

![Ten reader tasks with fields for first click, elapsed time and wrong turns](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/trail-developer-guide-screenshots-navigation-review.png)

</details>

[Contributing to the wiki](Contributing-to-the-wiki) · [Writing guide and page templates](Writing-guide) · [Review navigation, readability and images](Wiki-design-review)
