# Use a stamp or a drawing area on a form

[Visual editor](Visual-eForm-editor) / [Provider Preferences](Personal-preferences)

A signature box can be empty for a perfectly ordinary reason. The template has a place to draw, but nobody has drawn anything on this copy. A provider stamp works differently. CARLOS looks up an image that was saved earlier.

## Find the provider stamp

Open **Provider Preferences → Signature Stamp**. **Current Signature** shows the stored image. **Upload Signature Image** accepts PNG, JPEG or GIF. For a training example use a simple fictional mark. **Draw Signature** has a separate canvas.

**Save Drawing** stores the drawing. **Clear** empties the drawing area. **Delete Signature Stamp** removes the stored image. The distinction matters when you’re just trying to start a drawing over.

![Signature Stamp settings with an example image and drawing area](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-signature-stamp-settings-with-an-example-image-and.png)

## Add a drawing field

**An imported signature can be missing even after a successful save.** An OSCAR19 signature pad can leave a reference to the old server. Beta 11 can save that reference without prompting for another signature. It can’t display or print the old mark. PDF generation and faxing stop with an error in this case. A new drawing or a provider stamp is a different test. [Compare the reopened form and its PDF](eForm-print-checks) on a training copy. Keep the original intact and report the missing output to the migration lead.

In the Visual eForm Editor open **Form Building → Signature**. Put a signature pad on the page and make room around the edges. Save the template as a new eForm. In a new training instance, draw a small test mark, save and reopen the form. The drawing belongs to this copy.

![Signature tab and the signature pad control beside the page](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-signature-tab-and-the-signature-pad-control-beside.png)

![A separate signature pad on the page below a small two-colour test image](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-a-separate-signature-pad-on-the-page-below.png)

## Look for the mark in the output

The **Stamp** and **Closing Salutation** buttons in a Rich Text Letter can use a stored provider image. A drawing pad uses ink from the form itself. Check the saved form and the resulting PDF for the right kind of mark. A template imported from another system may refer to a file or an older signature pad that isn’t available here.

In the pictures below the red and black block is an image. The zigzag underneath it was drawn in the pad. After we reopened the saved copy and used **Clear** in the pad, the image stayed in place. Open the copy again after saving to see which marks were kept.

![A test line visible after reopening the saved form](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-a-test-line-visible-after-reopening-the-saved.png)

![Drawing cleared in the same form while the image stays in place](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/walk-drawing-cleared-in-the-same-form-while-the.png)

***Clear** acts on the drawing pad. Compare the two-colour image above it in both views.*

[Missing signatures](Tip-missing-signature) · [Printing letters](Letter-templates-and-printing)
