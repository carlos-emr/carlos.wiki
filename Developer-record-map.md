# Trace one booking and one PDF from the screen to the database

[Home](Home) / [All topics](Contents) / [Developers](Developer-guide)

Use an isolated, synthetic database and an authorized read-only connection. This example uses the restored Ontario training copy. Identifiers are specific to this database. Don’t substitute a real record in a public example.

## Start in CARLOS

[Sign in](Your-first-day#sign-in). Find **3017** by **Demographic No**. Open **Appointment History** and note the provider, date, time and status. The date link in our example referred to appointment **23**.

![The cancelled 10:30 booking on the restored clinic](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-demo-provider-columns-whohistory.png)

In **Master Record → Documents**, filter for **Office tour**. The matching row referred to document **4970**. The description is useful for the human check but isn’t a key.

![The practice letter in Jo’s filtered document list](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-document-destination-afterletter.png)

## Which numbers belong together?

```text
Master Record 3017
  |
  +-- demographic.demographic_no = 3017       provider_no empty
  |
  +-- appointment.demographic_no = 3017
  |     appointment_no = 23                   provider_no 999998
  |
  +-- ctl_document.module = 'demographic'
        module_id = 3017
        document_no = 4970
              |
              +-- document.document_no = 4970
                    docdesc = Office tour - practice letter
```

The two provider columns answer different questions. The document link also needs its **module**. A number alone doesn’t identify the kind of owner.

## Check the installed schema first

Compare the package with the deployed database. The latest successful version in this exercise was **1.0.59.83**. This is a Flyway migration version, separate from the Debian version.

![Four most recently installed Flyway entries on the receiving copy](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-reschema.png)

```sql
SELECT version, success
FROM flyway_schema_history
ORDER BY installed_rank DESC LIMIT 4;

SELECT demographic_no, provider_no
FROM demographic WHERE demographic_no = 3017;

SELECT appointment_no, demographic_no, provider_no,
       appointment_date, start_time, status
FROM appointment WHERE appointment_no = 23;
```

The demographic provider was empty. The appointment had provider **999998**, date **2026-12-22**, start **10:30** and status **C**. The screen displayed **Cancelled**.

![Demographic row with an empty provider field](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-reprovider.png)

![Appointment 23 with provider 999998 and status C](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-reslot.png)

## Follow the document link

The first table identifies the owner and document number. The second supplies the description.

![The demographic link from 3017 to 4970](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-relink.png)

![Description stored against document 4970](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-redesc.png)

```sql
SELECT l.module_id, d.document_no, d.docdesc
FROM ctl_document l
JOIN document d ON l.document_no = d.document_no
WHERE l.module = 'demographic'
  AND l.module_id = 3017
  AND d.document_no = 4970;
```

This should give one row in this database.

![The scoped join with one matching description](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-rejoin.png)

## Check the normal browser response

Use the description link to open the document. In the browser’s Network panel, look for the PDF request from that action. Compare its status, media type and actual content. Keep complete URLs, headers, patient data and browser exports out of reports.

Our local Playwright check recorded only the fictional row details, identifier matches, path, status, media type, byte length and digest. It found **200**, **application/pdf** and **36,041 bytes**.

![Selected observations from the practice browser and the PDF response](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/field11-developer-record-map-devreceipt.png)

Compare the digest with the [two saved downloads](Demo-recovery-letter#what-did-the-operator-compare). If the join works but the PDF doesn’t open, check the [restored file and service account](Recovery-checkpoints#5-test-a-real-file-as-the-application-user) before changing the query. Close the document and sign out.

[Architecture and codebase](Architecture-and-codebase) · [Database and migrations](Database-and-migrations) · [Whose name is on this booking?](Demo-provider-columns) · [Open the same letter before and after a restore](Demo-recovery-letter)
