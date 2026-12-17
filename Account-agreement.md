# Put a clinic notice below the sign-in button

[Home](Home) / [All topics](Contents) / [Clinic settings](Clinic-settings)

**Upload Login Exam** is the name to look for in this version. It opens the acceptable use agreement editor. The text you save here can be visible to anyone who reaches the clinic’s sign-in page. Use only wording approved for that audience.

## Find the control

[Sign in](Your-first-day) to the isolated practice clinic as an authorized administrator. Choose **Administration → System Management**. Look near the bottom of the expanded menu.

![System Management expanded in the Administration panel](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uaadmin.png)

![Upload Login Exam just below Manage Lookup Lists](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uactrl.png)

If the link is missing, check the role and the installation settings with the operator. We tested with `LOGINTEST=yes` and `show_aua=always` on a disposable installation. The first setting exposes the menu item. The second made the notice visible at page load. The clinic’s actual settings may differ.

## Read the existing text first

Choose **Upload Login Exam**. Our test began with **No text**. Keep a copy of any approved wording and the original validity choice before replacing it.

![A new practice installation with No text in the agreement preview](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uastart.png)

Choose a number and a unit for the validity period. We used **2** and **Weeks** to see which fields were saved.

![Two weeks selected in the validity controls](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uaduration.png)

There’s a separate **Forever** choice with a date. We looked at the controls, then cleared that choice for the two-week exercise. We didn’t wait for a period to expire.

![The alternative Forever setting and date control](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uaforever.png)

Choose a plain text file. Check the name beside **Agreement file** before using **Upload Login Exam**. On a shared clinic this changes what other people see.

![The chosen practice-room text file before upload](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uafile.png)

## Check both sides

The submitted text appeared in the preview. We closed the panel, chose the menu item again and read the first line back.

![The training wording after the upload](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uasaved.png)

![The agreement reopened through the Administration menu](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-account-agreement-uamenu.png)

Now open the clinic address in a separate signed-out browser. [Compare the same line under the sign-in button](Demo-agreement). If it’s missing, check the address, the display setting and the reopened preview before uploading anything again.

The notice is separate from **Clinic Messages** on the day sheet. [Find a notice that appears after sign-in](Tip-expiry).

[What does the clinic notice look like before sign-in?](Demo-agreement) · [What will this person see at the next login?](Sign-in-settings) · [Set up provider schedules and booking options](Clinic-configuration)
