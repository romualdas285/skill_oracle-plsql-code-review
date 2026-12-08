# Project Conventions

## Contents

1. Schema and object placement
2. Logging and history
3. Batch and scheduled processes
4. Debugging and tracing
5. Tables and data structures
6. Naming and variables

## 1. Schema and object placement

- Keep objects in the intended application schema. Do not put feature/reporting logic in supplier or core billing schemas when approved separation exists.
- Put database-link ownership and external Oracle calls in `DBLINK_OWNER`. Application schemas must use `DBLINK_OWNER` wrapper packages and read-only views, not direct links.
- Put external API/interface packages in the integration/API layer, normally `YBSLT`/`YBSLV`. Do not grant external systems low-level implementation packages.
- Use established job schemas for scheduled jobs and the Zabbix area for monitoring objects.

## 2. Logging and history

- Prefer common `tlog`/`slog` over feature-specific log tables.
- Use a history table only for durable process/business history. Define retention, partition large history, and register it for partition management.
- Log reproducible safe inputs as JSON/XML, calculated diagnostic values, and a correlation key such as UUID, `msisdn`, `ecode`, `account_id`, or `apinstance_id`.
- Redact secrets and unnecessary personal data. Document the redaction policy.
- Use `slog` levels consistently: ERROR for investigated failures; INFO for milestones; DEBUG only in debug mode.
- Include SQLCODE, SQLERRM, call stack/backtrace where useful.
- Do not use unguarded `DBMS_OUTPUT` in jobs or silently remove logging/history.

## 3. Batch and scheduled processes

- Separate read/select from execution where this improves retries, locking, or testing. Pass `%ROWTYPE`/records to independently callable execution units.
- Limit selected/processed rows per iteration with a configurable threshold where appropriate.
- Document whole-success, partial-success, or row-commit semantics and who commits, including any `do_commit` input.
- Define failed-row state, same-run/next-run retry, duplicates, reruns, stale locks, concurrent workers, and caller-visible result.
- Use `BULK COLLECT ... LIMIT` and `FORALL` only where measured volume benefits. Handle `SAVE EXCEPTIONS`, `SQL%BULK_EXCEPTIONS`, sparse collections, PGA use, and empty collections.
- Avoid row-by-row commits and commits inside reusable units.
- Use `FOR UPDATE NOWAIT/SKIP LOCKED` only with intentional queue ownership and timeout semantics.
- Prevent duplicate processing with state transitions, idempotency keys, and constraints.
- Prevent overlapping jobs unless concurrency-safe. Verify missed runs, timeout, owner, privileges, class, interval, logging, alerts, and restart.
- Make external API calls retry-safe or document non-idempotency.

## 4. Debugging and tracing

- Main process APIs should expose or derive debug/trace configuration. Pass it to private units only where needed.
- Guard debug SQL and `DBMS_OUTPUT`.
- Use `DBMS_UTILITY.GET_TIME` for elapsed expensive-step timing.
- Trace process name, step, elapsed time, row count, and correlation ID.
- Do not leave test/debug data in production code.

## 5. Tables and data structures

- Include an appropriate `id`; prefer identity columns on Oracle 19c+ for generated IDs.
- Use `TMP_[username]_[table_name]` only for temporary/one-off work. Remove deployment-only suffixed objects.
- Partition high-volume feature/history tables and use the intended tablespace, not `USR_DAT` by default.
- Deliberately define PK/UK/FK, nullability, defaults, and indexes.
- Store dates/timestamps in Oracle date/time types with NLS-independent conversion.
- Use typed JSON/XML/collections or normalized child rows instead of unstructured delimited text when appropriate.

## 6. Naming and variables

### Objects

- Tables: plural underscore names, e.g. `ACCOUNTS`, `CUSTOMER_ACTIONS`.
- Packages: singular descriptive underscore names, e.g. `ACCOUNT`, `PROVIDER_ACTION`.
- Views: `v_` + plural; materialized views: `mv_` + plural.
- Types: `t_`; sequences: `_seq`; indexes: `_idx[n]`; constraints: `_pk`, `_uk[n]`, `_fk[n]`.
- Trigger: `[B/A/I][I/U/D][R/S]_trg`.
- Boolean functions: `is_`, `can_`, or `do_`; retrieval functions: `get_`.
- Prefer long unambiguous names over arbitrary abbreviations.

### Variables

Use `[scope][type]_[name]` for new/refactored code unless the repository has a documented consistent convention. Do not rename a stable public API only for style.

- Scope: `g` global, `l` local, `pi` input, `po` output, `cp` cursor parameter, `c` cursor.
- Type: `v` varchar, `n` number, `i` integer, `d` date, `b` boolean, `ts` timestamp, `tstz` timestamp with timezone, `t` collection, `r` record/rowtype, `l` LOB, `w` raw, `x` XMLType, `q` other.
- Examples: `ln_count`, `lv_status`, `lr_account`, `lit_params`, `ll_document`.
- Use `%TYPE` and `%ROWTYPE` where appropriate.
