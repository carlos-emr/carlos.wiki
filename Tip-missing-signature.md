# Why is the signature missing from my PDF?

[Quick tips](Quick-tips) / [Stamps and drawings](eForm-signatures)

Open the saved form from **Current eForms**. Compare the signature area there with the same area on a newly generated PDF.

| Where the mark is missing | What to check |
| --- | --- |
| The editor and the saved form | Is this a stamp button or a blank drawing area? Look at **Provider Preferences → Signature Stamp → Current Signature** for a stamp. |
| Only the reopened form | Check that the subject and date match the instance you edited. |
| Only the generated PDF | Check page breaks, margins and whether the signature depends on an image the server can load. |
| Only an older imported form | Check its original image references and signature control in a training copy. Older pads can behave differently. |

**An imported signature can be missing even after a successful save.** An OSCAR19 signature pad can leave a reference to the old server. Beta 11 can save that reference without prompting for another signature. It can’t display or print the old mark. PDF generation and faxing stop with an error in this case. A new drawing or a provider stamp is a different test. [Compare the reopened form and its PDF](eForm-print-checks) on a training copy. Keep the original intact and report the missing output to the migration lead.

A text signature under **Account & Advanced** is separate from the stamp image. [Print checks](eForm-print-checks) shows how to compare the pages without sending anything.

![Current Signature and the image upload and drawing controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-signature-stamp-settings-with-an-example-image-and.png)

![The drawing area on a reopened test form with its zigzag mark](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-a-test-line-visible-after-reopening-the-saved.png)
