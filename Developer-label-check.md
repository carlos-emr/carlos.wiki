# Follow a translated button from the browser to the JSP

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

Take a short piece of text you can see on screen. We used **Verify Code** from the [second sign-in prompt](Verification-code). An empty prompt is enough. Leave setup images and entered codes out of the example.

![Verify Code as rendered in the English practice session](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-verification-code-mfgo.png)

## Find the text and its key

Start from the [source revision used in this guide](https://github.com/carlos-emr/carlos/tree/6835fa59bad1d0febd437c206fd0ea4045b0a69a). From the repository root, search the English bundle by value.

```bash
git grep -n -F '=Verify Code' -- src/main/resources/oscarResources_en.properties
```

The relevant key here is `mfa.otp.handler.verify.button`. Confirm the full entry by searching for the key.

![English resource line for the Verify Code button](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-label-check-devlabel.png)

## Find where the key is read

```bash
git grep -n -F 'mfa.otp.handler.verify.button' -- 'src/main/webapp/WEB-INF/jsp/mfa/*.jsp'
git ls-files 'src/main/resources/oscarResources_*.properties'
```

In this checkout `mfa_otp_handler.jsp` uses a message tag to set `otpVerifyButton`. Search by key if line numbers have moved.

![Message lookup in the OTP handler JSP](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-label-check-devmfa.png)

Compare the corresponding key in the bundles the project actually ships. This checkout listed English, Spanish, French, Polish and Brazilian Portuguese.

![Five locale-specific property files in the repository](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-label-check-devlocale.png)

## Recheck the visible control

Use separate practice browser profiles for the supported languages. Identify the same control by its window and purpose. Check its visible wording, keyboard focus and available space. If only one label remains English, check the key and fallback before assuming the entire profile was ignored.

For an example that doesn’t require MFA, [compare the Search menu and form](Demo-language). The schedule comparison covered all five preferences. We traced the verification button in **English**.

[Why does my colleague see different menu labels?](Browser-language) · [Why am I being asked for another code?](Verification-code) · [Match four browser checks to the reader’s screen](Developer-screen-tests)
