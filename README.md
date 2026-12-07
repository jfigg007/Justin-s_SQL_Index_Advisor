![Views](https://hits.sh/github.com/jfigg007/Justin-s_SQL_Index_Advisor.svg?style=flat-square&label=views&color=blue)


# Justin's SQL Index Advisor

Instance-wide missing index advisor for SQL Server:
- Collects and ranks missing index recommendations (DMVs) across all user DBs
- Optional safe auto-create with deterministic naming & guardrails
- Tracks usage; can auto-drop low-value indexes
- Redgate SQL Monitor integration (custom metric + details view)

> Works on SQL Server 2017+ (on-prem, IaaS, or Azure SQL Managed Instance). Not Azure SQL Database: the scripts use cross-database `USE`. See the [FAQ](docs/faq.md).

## Quick start
1. Open SSMS → run `install.sql` in your maintenance DB (default `DBA_Maint`).
2. Drive workload (HammerDB TPC-C or your app).
3. Collect & review:
   ```sql
   EXEC IndexAdvisor.usp_CollectMissingIndexes @TargetDb = N'tpcc', @MinSeeks=1, @MinImpactScore=1;
   SELECT TOP 20 * FROM IndexAdvisor.vHighImpactMissingIndexDetails ORDER BY ImpactScore DESC;
   ```
4. Preview create (WHATIF):
   ```sql
   EXEC IndexAdvisor.usp_ImplementTopMissingIndexes @TopN=3, @ImpactThreshold=2000000, @WhatIf=1, @Online=0;
   ```

## Scheduling (suggested)

| Job | Proc | Cadence |
|---|---|---|
| Collect | `IndexAdvisor.usp_CollectMissingIndexes` | hourly. DMVs reset on restart, so frequent collection keeps history |
| Implement | `IndexAdvisor.usp_ImplementTopMissingIndexes @WhatIf = 0` | maintenance window, after reviewing `vHighImpactMissingIndexDetails` |
| Track | `IndexAdvisor.usp_TrackIndexUsage` (`@AutoDrop = 1` only once you trust it) | daily |

Only `PENDING` findings are implemented. Set `IsSuppressed = 1` on a finding to keep it out permanently.

## Permissions

The SQL Agent job owner needs `VIEW SERVER STATE` (DMVs) and rights to create/drop indexes in each target database (in practice, sysadmin or `db_owner` / `db_ddladmin` per DB). Generated `CREATE INDEX` statements are fully quoted.

## Upgrading

Re-run `install.sql`. Existing findings and the `IndexImplementations` log are kept.

## Why not just “automatic tuning”?
Microsoft’s automatic tuning is strongest in Azure SQL and is intentionally opaque. Justin's SQL Index Advisor gives you:
- **Control** (thresholds, bands, caps, WHATIF)
- **Auditability** (tables, views, logs)
- **Integration** (Redgate alerts) and **governance** (CAB-friendly)
- **Works anywhere** you can run SQL Server

## Support
Best-effort only; no SLAs. Please open an Issue with:
- SQL Server version/edition
- Exact error text
- Minimal repro (schema + query)
