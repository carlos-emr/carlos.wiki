# Where did the upgrade stop?

[Home](Home) / [All topics](Contents) / [Guided demos](Guided-demos)

**Before you start** · Operator access and a disposable server with a checked recovery copy.

**Start on the receiving side.** Begin at the shell with [the upgrade comparison](Upgrade-comparison). Keep users out during package work. [Sign in](Signing-in-and-navigation) only when the operator releases the system for the workstation check.

**Keep the clinic closed to new writes while an upgrade is unresolved.** Read the first error, make sure the package manager has finished, then check the installed state. A version number alone can be misleading.

We used one isolated BC practice server for two successive checks on Ubuntu 26.04. The first stopped at simulation. In the second we deliberately paused the rehearsal after unpacking. There was no power failure or interrupted database operation. On a clinic server use the [normal upgrade](Upgrades-and-migration) with the complete, verified package set.

## First stop. The simulation failed

Here's our starting point. Both application packages were **beta 10**, the command-line tool was **1.3.7**, and the province was **bc**. The package audit returned no rows.

![Starting package versions, empty audit and BC selection](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resbegin.png)

For this demonstration we left the companions out of the simulation. The result was **exit 100**. Look for the dependency lines. The installed DrugRef package expected the older application. The new application also needed a newer ModSecurity library.

![Incomplete simulation refused because the package requirements conflict](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resmissing.png)

**Did anything change?** We checked the installed versions again. Both still said beta 10. We also recorded six PDF hashes and three counts in a private comparison directory.

![Unchanged application versions and the original comparison totals](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resold.png)

### Check the whole plan

In a directory containing only the verified files for this release, simulate the complete set.

```bash
sudo apt-get -s install --no-remove ./*.deb
```

Read the proposed removals, dependencies and versions before continuing. **Five upgrades, zero removals** was the result on this machine. Another release or installation may need a different set. The picture is an extract from the saved plan.

![Five planned upgrades including both CARLOS packages and the two ModSecurity packages](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resfull.png)

Confirm a recent successful backup **and** restore drill for the installation you will change. We made a fresh full backup and ran verification before proceeding. Keep the actual recovery material accessible off the machine.

![Last successful backup and restore drill timestamps on the practice server](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-ressnap.png)

## Second stop. The files are already there

At the controlled pause, the new package files had arrived. We let the package operation finish before inspecting it. These commands only read state.

```bash
sudo dpkg --audit
dpkg -l carlos-emr carlos-emr-drugref carlos-ctl
systemctl is-active carlos-emr
```

![Package audit listing packages unpacked but not yet configured](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resopen.png)

The first two letters were **iU**. The requested action was install and the current state was unpacked. Both version strings already said beta 11. The service was inactive. There was **no** `.install-incomplete` marker at this point.

![New versions alongside iU, an absent marker and an inactive service](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-reswait.png)

**Which evidence matters here?** The audit named unconfigured packages. Waiting for a marker or simply restarting the application would have missed them.

## How this copy recovered

All dependencies were present and the only interruption was our planned pause. We checked the entire pending list and finished the waiting configuration with `sudo dpkg --configure -a`. This operates on **all** pending packages. Don't use it to guess your way past a failed migration, unexpected removals or an unexplained error. [Match the first failure to the recovery procedure](Upgrade-recovery).

We waited for deployment, ran `sudo carlos-ctl check` and repeated the audit. It returned no pending packages. The four service checks below all returned **active**.

![Clean audit, CLI 1.5.2 and both configured beta 11 packages with four active services](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-resnow.png)

### Compare before reopening

Our comparison kept the same row order on both sides.

| Check | Before | After |
|---|---:|---:|
| Patient records | 3,000 | 3,000 |
| Appointments | 11 | 11 |
| Providers | 24 | 24 |
| Sample PDFs | 6 | 6 matching hashes |

![Six checksums verified and all three pairs of counts unchanged](https://raw.githubusercontent.com/wiki/carlos-emr/carlos/images/guide11-demo-upgrade-stop-rescompare.png)

The filenames in this check refer to our own comparison files. CARLOS doesn't generate `documents.sha` or `counts` for you. Keep your own baseline with the rehearsal record. Check a permitted sign-in, a known record, a document and the clinic's configured services before allowing work to resume. For a host replacement, [test the move separately](Restore-rehearsal).

[When an upgrade stops or checks fail](Upgrade-recovery) · [Upgrade CARLOS on Ubuntu](Upgrades-and-migration) · [Download and verify the Debian packages](Download-and-verify-packages) · [Check a backup on a second host](Restore-rehearsal)

## Check the result and finish

Recheck both package versions and service health before the workstation handover. These staged pauses belong in a rehearsal only.

[Workstation checks](Workstation-checks)
