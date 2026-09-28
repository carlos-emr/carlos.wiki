# Performance and capacity

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Find out where a slowdown comes from and plan for growth in clinic activity and stored records.

**For:** Technical staff investigating slow responses or planning server resources.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## Find the slow part

Record the screen or task, its usual and current response time, the number of affected users, and recent changes. Check whether a single browser or network path is affected before changing server settings. Compare CPU, memory, swap, disk space and latency, MariaDB activity, and application logs at the time of the complaint. External lab, fax, or drug services may add delay outside CARLOS.

Document storage and backups grow alongside the database. Watch `/var`, which holds the database, document store, and local backup tier on the package layout. Repeated restarts and out-of-memory exits can indicate that the Java heap is too large for the host; the heap in `carlos-emr.env` must leave room for MariaDB and the OS.

> **SCREENSHOT NEEDED — OP-CAPACITY:** Capture a synthetic slow request's timestamp beside server memory, disk, and application log summaries. Show the measurement period and units, not just a single unlabelled number.

Agree on a baseline with the clinic before changing a setting. Change one factor, repeat the same task, and check other work for regression. Keep the before and after measurements with the change record.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Requirements and compatibility](Requirements-and-compatibility) · [Server configuration reference](Server-configuration-reference)
