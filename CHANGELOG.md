# Changelog

## [1.1.0] - Unreleased
- **Security/correctness:** column names are re-quoted (`QUOTENAME`) when building `CREATE INDEX`. Unquoted names broke on spaces or reserved words, and a crafted column name could inject T-SQL that ran as the job's login. New helper `IndexAdvisor.ufn_QuoteColumnList`.
- **Implementor only picks `PENDING` findings.** Already created/skipped/failed/dropped findings used to take the `@TopN` slots forever, so new recommendations were never implemented and auto-dropped indexes were re-created.
- **Re-running `install.sql` keeps the audit log**: `IndexImplementations` is created once instead of dropped and recreated.
- CI: workflow moved to `.github/workflows/` (it never ran from `workflows/`); syntax check is blocking, style lint is report-only. `.sqlfluff` raises the 20 KB file limit that made sqlfluff skip `install.sql`.

## [1.0.0] - 2025-11-03
- Initial public release
- Fixed collector scope (OBJECT_SCHEMA_NAME/OBJECT_NAME; single-batch per DB)
- Deterministic naming + safe CREATE builder (ONLINE/FF/MaxDOP clauses fixed)
- Views for Redgate; implementor + tracker procs
