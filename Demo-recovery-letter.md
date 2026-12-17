# Open the same letter before and after a restore

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

An operator and a practice user can divide this exercise. The user knows a document they can recognize. The operator knows which copy is open. Follow the two sides of the [isolated recovery exercise](Recovery-checkpoints) at different times. Keep a single writable system.

## On the source

[Sign in](Your-first-day#sign-in) to the source training clinic before the backup. Check the address and ask the operator to confirm which server it reaches. Both schedules can look identical.

![Source day sheet before the backup](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-beforesession.png)

Open **Search**. Choose **Demographic No** and enter your test number. We used **3017**.

![Source search with one result for 3017](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-beforesearch.png)

Open the Master Record. Check the number again. Look under **Resources** for **Documents**.

![Master Record 3017 on the source with Documents at the left](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-beforechart.png)

Open the list. Ours had five entries.

![Five rows before using the document search box](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-beforeitems.png)

Enter **Office tour** in the small search box above the list. Only **Office tour - practice letter** remains. Note the description and date.

![Source list filtered to one practice letter](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-afterletter.png)

Open the description. Check the page itself, including its heading. Close the windows and [log out](Your-first-day#log-out) before handing back to the operator.
The operator also recorded the file size and digest for the source letter. Our test manifest was called **letter.sha**.

![Source file size and SHA-256 before the receiver comparison](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-osletter.png)

## On the receiver

Wait for the operator to finish the [database and file checks](Recovery-checkpoints) and confirm the isolated address. **Sign in with your authorized restored clinic account.** Once the original database has replaced the fresh one, its users are the ones you’re checking. If you can’t get in, stop and confirm the host and account with the operator.
The day sheet looked identical. We opened **Search** and checked which search mode came up.

![The receiver’s Patient Search window initially opens in Name mode](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-restorefind.png)

Repeat **Search → Demographic No** with the same number.
Check the Master Record and open **Documents**.

![The same record number and Resources links on the receiver](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-restorefile.png)

Count the entries before filtering.

![Same five descriptions in the restored list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-afteritems.png)

Filter with **Office tour** again. Our filtered row looked [exactly like the original](#on-the-source). If the description is here but the file won’t open, report those two results separately.
Open the file, compare it and [log out](Your-first-day#log-out).

![The letter displayed by the receiving installation](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-afterpdf.png)

## What did the operator compare?

We kept the two fictional downloads separately. Both contained **36,041 bytes**. The SHA-256 digests agreed and **cmp** found no differences.

![Both saved PDF files with equal lengths, matching digests and a byte comparison](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-recovery-letter-repdf.png)

This confirms the contents of that one download. Check additional samples appropriate to the move. [See a case where the list worked but the file didn’t](Restore-rehearsal#open-the-restored-chart-on-the-receiving-server).

[Check a CARLOS restore from the backup to the browser](Recovery-checkpoints) · [The service is active. Can staff sign in yet?](Service-startup) · [Which server am I checking after a move?](Receiver-checks)
