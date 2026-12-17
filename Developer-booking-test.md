# Add a focused test for the Paste button

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

What should happen to **Paste** when another user’s booking lock is released? The existing test helper can model a layout where Paste is the only button. This small exercise adds coverage without changing the appointment screen.

[New to the project? Build and sign in locally first](Development-environment). The test itself runs from the repository root with Node.js.

## Reproduce the starting point

Work in a clean local checkout. We used [6835fa59bad1](https://github.com/carlos-emr/carlos/tree/6835fa59bad1d0febd437c206fd0ea4045b0a69a) with Node 24.19.0.

![Source revision and Node version used for the exercise](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devrepo.png)

From the repository root, run the focused test first.

```bash
node --test scripts/appointment-booking-visibility.test.js
```

Our unmodified file passed six tests.

![Six existing checks for booking controls and location initialization](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devfocus.png)

The test loads `updateBookingButtonVisibility` from [addappointment.jsp](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/src/main/webapp/WEB-INF/jsp/appointment/addappointment.jsp). The helper `form(ids)` gives each requested button a style and supplies a minimal document to the function. This test needs the actual JSP and the repository’s scripts in the checkout.

## Add one case

Append the following to [appointment-booking-visibility.test.js](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/scripts/appointment-booking-visibility.test.js) in your practice checkout.

```js
test('a Paste-only layout recovers after a foreign lock is released', () => {
    const f = form(['pasteButton']);
    f.refresh(true);
    assert.equal(f.buttons.pasteButton.style.display, 'none');
    f.refresh(false);
    assert.equal(f.buttons.pasteButton.style.display, '');
});
```

Keeping the **same** button across both calls matters. If you construct the form a second time, its initial blank display value can hide a failure to restore visibility.

## Check the change

```bash
git diff --check
git diff -U1 -- scripts/appointment-booking-visibility.test.js
node --test scripts/appointment-booking-visibility.test.js
```

We applied the example in a separate checkout. The diff adds one test and leaves the application code untouched.

![The actual seven added lines in the local test file](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devdiff.png)

Look for the added case by name and a total of seven passes.

![The new Paste-only case in the list of seven passing tests](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devnow.png)

## Run the adjacent test file too

```bash
node --test scripts/appointment-booking-visibility.test.js scripts/appointment-calendar-recurrence.test.js
git status --short
```

Before the edit, the pair had twelve tests.

![Twelve tests on the original revision](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devpair.png)

After the edit there were thirteen, with one modified file.

![Thirteen tests passed in the separate checkout](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-booking-test-devnear.png)

The test covers a display property in a simulated document. It doesn’t exercise the server’s lock lifecycle or two real browsers. Use the [Playwright walkthrough](Developer-playwright-walkthrough) for a change that affects what staff actually see. The extra case is an exercise in this guide. It isn’t part of the referenced revision.

[Make your first code change](Your-first-code-change) · [Reproduce a guide with Playwright](Developer-playwright-walkthrough) · [Contributing code](Contributing-code)
