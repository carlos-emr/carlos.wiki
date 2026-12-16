# Review converted phone and fax numbers

[Home](Home) / [Clinic administration](Clinic-administration) / [Upgrades](Upgrades-and-migration)

Use this checklist when an upgrade or import changes the way numbers are stored. Put the clinic's records lead and a staff member who knows its directories together for review. Keep the conversion report and originals in protected storage.

## Before conversion

- Verify a consistent backup and a restore on an isolated machine. The conversion has no automatic undo. Record the package versions and the coverage of each phone directory.
- Inspect the dry run. Count local numbers by field and ask whether a single area code really applies to them. A clinic near an area code boundary or one serving several regions may need individual checks.
- Only use `--local-area-code NNN` where the approved migration procedure supports it and the clinic has confirmed one choice. Local faxes and service exchanges cannot be completed from this choice. Use the original options on resume.

## Work the review list

1. In **Administration → System Management → Phone numbers to review**, start with emptied and unreadable fields. Check the pharmacy and referral fax directories before relying on them for outgoing communications.
2. Compare a flagged value against the original source. Check whether a prefix was supplied, whether an extension moved, which number is preferred and whether free text was placed in a note. A number that looks well formatted can still belong to the wrong person.
3. Follow the record link to correct the value. Patient details require chart access. Reopen the record and verify the number. Marking notes seen moves the review marker and keeps the original. It does not correct a field.
4. Review affected eForms, report templates and saved queries. Test a fictional extension, an international contact and a missing number. Inspect both the displayed value and a newly generated letter or fax preview.
5. Check older jobs separately. A historical form or a queued fax can still contain the previous number. Follow [fax reconciliation](Fax-setup-and-delivery) before resending.

![Phone numbers to review with category list, table filter, grouping option and Apply](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/phone-queue.png)

*Select a category on the left and check the table filter before interpreting an empty list.*

### Three ways to narrow the list

**Start with the category.** We clicked **Conflicting extensions** under **Worth a look**. The blue highlight tells you which list you’re reading.

![Review categories with Conflicting extensions highlighted and Conversion history at the bottom](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-phone-review-categories.png)

**Check the table name.** Back in **To review**, we chose **demographic**, ticked **Group by value** and clicked **Apply**. “No matching entries” applies to this selection. Other tables and categories have their own results.

![To review with demographic selected, Group by value on and no matching entries](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-phone-review-filter.png)

**Check the conversion itself.** Click **Conversion history** at the bottom of the list. This training run has separate rows for clinic phone and fax. Read **Details** and **Count** together.

![Conversion history with the run information, clinic phone and fax rows, details and counts](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/tour-phone-review-history.png)

For a closer look at a single record, [follow Jo’s extension through a change](Practice-clinic#2-follow-a-phone-number).

## Interpret the counts

| Count | Meaning |
| --- | --- |
| `changed` | Changed stored values, including notes that received text. One person may account for several changes. |
| `addedRows` | Additional preference or comment rows, counted separately. |
| `emptied` | A subset of the moved-text totals. Adding it again overstates the work. |
| `notStored` | Values left outside the expected format. Investigate every occurrence and any skipped production fields. |

## For operators with late legacy data

The ordinary upgrade and import procedures already include conversion. On an **already migrated** installation that subsequently received legacy values, start with `sudo carlos-ctl phone-convert --dry-run`. Check the report with the clinic, take a verified backup and schedule downtime. The write requires stopped application writers. Follow the [conversion sequence](https://github.com/carlos-emr/carlos/blob/6835fa59bad1d0febd437c206fd0ea4045b0a69a/docs/phone-numbers.md) and repeat the review after restart. A clean repeat can still record a run marker.

[Contact updates](Patient-contact-and-follow-up) · [Migration walkthrough](Migrating-from-OSCAR19) · [Downtime and return](Downtime-and-return-to-service)
