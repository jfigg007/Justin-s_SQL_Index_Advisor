# FAQ

### Does this replace Microsoft Automatic Tuning?
No. It complements it. Microsoft handles plan correction in Azure SQL, but Index Advisor provides auditability, configurability, and works everywhere.

### Can it run on Standard Edition?
Yes — just keep `@Online = 0` in creation commands.

### What about duplicate or overlapping indexes?
The collector fingerprints recommendations. The implementor checks deterministic index names, avoiding duplication.

### Can I run it read-only?
Yes — set `@WhatIf = 1` in the implementor for advisory mode.

### Does it slow down production?
The collector is lightweight (reads DMVs only). Implementor and Tracker are manual or scheduled during maintenance windows.

### Will it work on Azure SQL?
**Azure SQL Managed Instance:** yes. Use advisory (`@WhatIf=1`) mode if automatic tuning is on, since the two may conflict.
**Azure SQL Database (single database / elastic pool):** not as shipped. The scripts switch databases with `USE` (install, collector, implementor, tracker), which Azure SQL Database doesn't support. It would need a per-database install without the cross-database loop.

### Is it safe to re-run install.sql?
Yes. Tables are created only if missing (findings and the implementation log are kept); functions, views and procedures are replaced with `CREATE OR ALTER`.
