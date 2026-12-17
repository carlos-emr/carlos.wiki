# What will staff be able to open after a move?

[Home](Home) / [All topics](Contents) / [Operations](System-administration)

Start with what you have. An older clinic export, a running CARLOS server and a CARLOS backup call for different procedures.

| I have… | Start here | Before anyone signs in |
|---|---|---|
| A new server with no patient data to bring over | [Choose an installation path](Installation-paths) | Check the installed version and [first login](After-installation). |
| An OSCAR19 database, documents and settings | [Inventory the delivery](Migration-handover), then [assess it](Migrating-from-OSCAR19#4-assess-the-backup) | Keep the CARLOS destination stock and unused through the import. |
| A working CARLOS clinic changing versions | [Check upgrade compatibility](Upgrade-compatibility), then [upgrade](Upgrades-and-migration) | Keep the starting packages, settings and recovery point together. |
| A CARLOS backup for a replacement server | [Rehearse the restore](Restore-rehearsal) | Isolate the receiver. Verify the database and matching files before starting a browser check. |

## If the source is OSCAR19

Ask for a decision against each class of data in the assessment. “We have a copy” can mean several things.

| What the assessment identifies | Where to check it | What to show at handover |
|---|---|---|
| Records with a supported destination | Import and verification reports, then the matching CARLOS screen | Find a known training entry using its identifiers and check dates and relationships. |
| A document row and the corresponding file | Document archive, exception list and the opened document | Show the file itself. A row in a list proves only the listing. |
| A retired or unknown table | Archive inventory, including `o19_archive` and applicable `import_archived_` tables | Record who can retrieve it and how. Archive-only data has no CARLOS screen. |
| A removed or unknown column | Reported archive copy and `import_archived_` column | Identify the old field and its retained location. |
| Reference rows and mixed tables | Merge report, retained source copy and live values | Compare by meaning and natural key. Shared keys can use CARLOS values and an imported row can have a different ID. |
| Source settings | Preview and translated settings fragment | Record the reviewed local values and the person responsible for applying them. |

For example, an older generic intake table may be preserved only in the archive. Use the assessment for **this clinic**. A feature name alone doesn’t tell you whether that table held anything.

## Two checks that answer different questions

Did all the delivered files arrive as sent? In this earlier import rehearsal all four checks passed.

![Successful comparison against the delivery manifest](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19input.png)

Did the original document archive contain everything named by the database? In the same exercise document **3** was already missing.

![Assessment identifying an absent document by number and filename](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-migrating-from-oscar19-o19absent.png)

Resolve or explicitly account for gaps before the real import. Keep the assessment, exception list and archive inventory before cleanup. [Review the verdict](Migrating-from-OSCAR19#read-the-decision-before-the-next-command) with the person responsible for accepting the move.

## At handover

Keep a short record for each sample. Include the source identifier, destination or archive location, what actually opened, any difference, who reviewed it and when. Use a protected clinic record for the real evidence. Keep names, exports and screenshots out of public tickets. Agree on a stop time and the single system that will accept writes. A successful rehearsal doesn’t switch the live clinic.

[Which server am I checking after a move?](Receiver-checks) · [What must arrive before an OSCAR19 import?](Migration-handover) · [Compare an upgrade before reopening CARLOS](Upgrade-comparison) · [Check a CARLOS restore from the backup to the browser](Recovery-checkpoints)
