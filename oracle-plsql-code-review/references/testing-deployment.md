# Testing, Migration, and Deployment

## Contents

1. Test coverage
2. utPLSQL conventions
3. Testability
4. External and volume tests
5. Migration comparison
6. Deployment gate

## 1. Test coverage

Require normal, boundary, NULL, empty, zero, maximum, `NO_DATA_FOUND`, `TOO_MANY_ROWS`, duplicates, conversion failures, lock conflicts, rollback, rerun/idempotency, concurrent worker, bulk partial failure, debug/log branches, and external timeout/retry behavior as applicable.

Match tool to test:

- Unit: utPLSQL for isolated rules.
- Integration: utPLSQL/SQL scripts with real tables, constraints, and wrappers.
- End-to-end: complete source-to-target workflow.
- Regression: preserved behavior and historical defects.
- Smoke: compile, grants, synonyms, environment dependencies, one representative path.
- Performance: DBMS_XPLAN, SQL Trace/TKPROF, SQL Monitor, AWR where licensed.
- Load/stress: Swingbench, JMeter, or representative custom workload.
- UAT: business-owned scenarios and sign-off.

Never claim tests passed without output/log evidence.

## 2. utPLSQL conventions

- Use utPLSQL 3.x or the approved framework in a separated test schema/repository.
- Name suites `test_<unit>` or `ut_<unit>` consistently. Name procedures by behavior, e.g. `creates_account`, `rejects_duplicate_account`.
- Put annotations on separate lines: `%suite`, `%suitepath`, `%test`, `%beforeall`, `%beforeeach`, `%aftereach`, `%afterall`.
- Prefer `%rollback(auto)` or controlled savepoints. Use `%rollback(manual)` only for deliberate transaction management.
- Keep fixtures deterministic; do not rely on exact sequence values unless controlled.
- Do not depend on execution order or real production data/external APIs.
- Separate unit, integration, end-to-end, and regression suites when setup cost differs.
- Assert output/state, not only successful completion.
- Verify the installed utPLSQL API/runner syntax before prescribing an exact `ut.run` overload.

Example:

```sql
CREATE OR REPLACE PACKAGE test_account AS
    -- %suite(Account API tests)
    -- %suitepath(app.account)
    -- %rollback(auto)

    -- %test(Creates an account)
    PROCEDURE creates_account;
END test_account;
/
```

Use matchers such as `to_equal`, `to_be_true`, `to_be_false`, `to_be_null`, `to_be_not_null`, `to_have_count`, `to_be_empty`, and `to_raise` where supported by the installed version.

## 3. Testability

- Separate read, decision, transformation, DML, and integration where it materially improves isolation.
- Make thresholds, commit policy, batch limits, trace flags, and environment configuration explicit.
- Keep private reusable units free of COMMIT and autonomous transactions.
- Do not add test-only public procedures or dynamic SQL.
- Test private logic through public behavior unless it is a reusable high-risk business rule; then move it to a legitimate focused package.
- Make clocks, randomness, NLS, and identifiers deterministic or injectable.
- Use correlation IDs to isolate test rows/logs.
- Verify no-commit behavior with savepoints/rollback.

## 4. External and volume tests

- Stub only an existing small integration boundary. Prefer observable state over implementation mocks.
- Test real Oracle constraints and SQL semantics.
- Exercise success, timeout, retry, duplicate delivery, non-idempotent behavior, and partial success.
- Include representative volume, indexed/non-indexed predicates, NULL-heavy/duplicate data, large collections, and worker concurrency.
- Review significant execution plans and bounded thresholds.

## 5. Migration comparison

For Oracle upgrades such as 11g to 19c, run identical controlled inputs on both versions and compare:

- business keys and row counts;
- target row values;
- source state/deletion/status;
- error paths and logging;
- execution plan and plan hash as diagnostic evidence;
- estimated versus actual rows;
- buffers, physical reads, CPU, elapsed time;
- object validity, grants, synonyms, DB-link wrappers, and NLS/optimizer differences.

Normalize/exclude only documented non-deterministic values such as generated IDs or current timestamps. A plan difference alone is not a functional defect.

## 6. Deployment gate

Verify before approval:

- target database version/edition, schema, and source synchronization;
- compile order: required DDL/data/grants, package specs before bodies;
- `PLSQL_WARNINGS` and warnings-as-errors policy;
- invalid/dependent objects, synonyms, grants, DB-link ownership, and API compatibility;
- tables, constraints, indexes, sequences, partitions, history retention/management;
- scheduler owner, privileges, class, interval, overlap, missed-run/restart behavior, logging, and alerts;
- rollout/rollback scripts for code, data, and state;
- old workers/package versions compatible with new state/transaction formats;
- test/staging evidence, review reconciliation, task/source mapping;
- removal of suffixed temporary deployment objects.
