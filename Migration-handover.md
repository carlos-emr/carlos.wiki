# What must arrive before an OSCAR19 import?

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

**[Print the one-page receiving sheet (PDF)](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/CARLOS-migration-handover.pdf)** · [Open the illustrated rehearsal](Demo-migration-check)

An OSCAR19 transfer needs a database **and** its files **and** the settings that tell you how the source used them. Keep one set together, including the assessment and a record of when writes stopped. The CARLOS importer is **experimental**.

[Compare the two servers](Receiver-checks) · [Print the comparison sheet](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/examples/Receiver-checks.pdf)

**Have the files already arrived?** [Use the nine import checkpoints](Migrating-from-OSCAR19#the-short-route-through-an-import) to go from the delivery to an acceptance decision.

## At the sending end

Record the source version, province, bundle reference, freeze time and time zone. Use one consistent point for the dump, its documents and the source comparison. Agree on a protected transfer and where the source will be retained.

Get baseline counts you can recognize at the other end. The fictional source here had four patients, two bookings and five providers.

![Counts from the fictional source before the handover](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-insource.png)

| Bring | What to check before accepting it |
|---|---|
| Database dump | Complete, readable export from that freeze. Record its exact byte size. |
| Document archive | Check its top directory and the branches you expect. Include eForm assets. |
| Deployed `oscar.properties` | Use the copy from the source installation. Treat it as confidential. |
| Source table digests | Produce these with the matching preflight tool. Keep the report with them. |
| Sender's file manifest | Obtain through the agreed trusted route. Include each file's name, byte count and SHA-256. |

Here are the first three files. The sizes in this picture are rounded. Use `stat -c '%s %n'` followed by the filenames for exact bytes on Ubuntu.

![Database dump, document archive and source properties alongside one another](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-infiles.png)

Our archive started with `oscar_mcmaster/`. Check the listing without unpacking the files onto an application server. The names on a real installation can identify patients, so keep the listing private.

![First directories and fictional filenames inside the received archive](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-indir.png)

The table digest and preflight report have different jobs. The JSON comparison describes source data. The preflight report tells you what needs a decision.

![Source digest and assessment files kept with the delivery](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-o19digest.png)

## Two ways a file can be missing

**1. A whole archive didn't arrive.** On the receiver we checked the sender's manifest from inside the bundle directory.

```bash
sha256sum --check SHA256SUMS
```

![Missing document archive causes the manifest check to fail](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-inmissing.png)

Stop here. Ask for the missing file from that freeze or a complete new set. Keep a mixed delivery out of the import directory. Check the entire manifest again.

![Four delivered files matching the sender's checksums](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-inpass.png)

**2. An individual scan was already absent.** Every file on the manifest arrived intact. The source database still referred to document 3.

![Three document filenames in the synthetic source including the deliberately missing scan](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migration-handover-o19tables.png)

The target preview looked inside the backup and found no matching scan. This requires a separate decision even though the transfer succeeded.

![Document 3 identified as absent from the archive with the proposed notice filename](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19absent.png)

## Hand over a decision

Keep the source assessment, target preview, exception references and an owner for each unresolved item with the bundle. Any changed source or replacement archive means a fresh comparison. Keep private details out of the printable sheet.

**Ready for preview** means the inputs and target are identified. A real import still needs a review of the preview and a tested way back. [See the experimental importer instructions](Migrating-from-OSCAR19).

[Migrate from OSCAR19 to CARLOS](Migrating-from-OSCAR19) · [Rehearse an OSCAR19 import from receipt to first sign-in](Demo-migration-check) · [Check a backup on a second host](Restore-rehearsal)

[What can staff open, and what will be archived?](Move-decision)
