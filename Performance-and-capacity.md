# Performance and capacity

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

Capacity planning starts with how the clinic actually uses CARLOS. A small office with heavy document scans can run into a different limit from a larger clinic with few attachments. Use several observations over time, especially during the busiest hours, before deciding that a single slow request means the server needs more hardware.

## Find the slow part

Record the screen or task, its usual and current response time, the number of affected users, and recent changes. Check whether a single browser or network path is affected before changing server settings. Compare CPU, memory, swap, disk space and latency, MariaDB activity, and application logs at the time of the complaint. External lab, fax, or drug services may add delay outside CARLOS.

Document storage and backups grow alongside the database. Watch `/var`, which holds the database, document store, and local backup tier on the package layout. Repeated restarts and out-of-memory exits can indicate that the Java heap is too large for the host; the heap in `carlos-emr.env` must leave room for MariaDB and the OS.

> **SCREENSHOT NEEDED — OP-CAPACITY:** Capture a synthetic slow request's timestamp beside server memory, disk, and application log summaries. Show the measurement period and units, not just a single unlabelled number.

Agree on a baseline with the clinic before changing a setting. Change one factor, repeat the same task, and check other work for regression. Keep the before and after measurements with the change record.

After any capacity change, compare the same measures over a similar period and ask staff whether the task improved. Record the old and new values with units and dates. That gives the next operator a baseline and avoids repeating a change that did not solve the problem.

## Related pages

[Monitoring and troubleshooting](Monitoring-and-troubleshooting) · [Requirements and compatibility](Requirements-and-compatibility) · [Server configuration reference](Server-configuration-reference)
