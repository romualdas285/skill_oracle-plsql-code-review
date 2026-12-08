# Oracle and PL/SQL Review Checklist

## Contents

1. Architecture
2. SQL correctness
3. Performance
4. Transactions
5. Exceptions and observability
6. Security
7. Concurrency and integrity
8. Datatypes and NLS
9. Dynamic SQL
10. Packages and APIs

## 1. Architecture

- Keep units cohesive and split calculation, data access, integration, and orchestration.
- Prefer pure functions for classification/calculation. Make SQL, state, time, randomness, and external calls explicit dependencies.
- External/API packages must not contain business logic. Isolate technical data access from business transformation.
- Avoid mutable package state in reusable/API/integration packages.
- Do not add test-only public routines. Test observable public behavior or move a reusable business rule to a focused `*_rules`/`*_repository` package.

## 2. SQL correctness

- Use ANSI joins in new code; reject legacy `(+)` additions.
- Check every UPDATE/DELETE/MERGE key predicate, duplicate-producing joins, MERGE duplicate source rows, and concurrent target changes.
- Check nullable `NOT IN`; use `NOT EXISTS` where appropriate.
- Use `EXISTS` for existence checks. Avoid `SELECT *` except intentional rowtype patterns.
- Define zero-row and duplicate-row contracts for `SELECT INTO`. Do not hide `NO_DATA_FOUND`, `TOO_MANY_ROWS`, or conversion failures.
- Cursor FOR loops with zero rows do not raise `NO_DATA_FOUND`.
- Verify deterministic `ROWNUM`/`FETCH FIRST` and ordering.
- Check NULL behavior, datatype precedence, aggregation cardinality, and row-losing transformations.
- Prefer set-based DML where it expresses the same operation more safely.
- Use inline cursor FOR loops for one-use local queries; named parameterized cursors for conceptual/complex/repeated datasets; explicit OPEN/FETCH/CLOSE only when control is required.
- Encapsulate a stable business data-access contract, not SQL text similarity. Keep genuinely different joins, locks, current/history semantics, and calculations local.

## 3. Performance

- Request actual/estimated plans for significant SQL and representative bind/data distributions.
- Check indexable predicates, bind usage, implicit conversions, functions on indexed columns, ORs, IN lists, N+1 behavior, nested cursors, repeated package calls, and row-by-row DML.
- For actual runtime evidence use `DBMS_XPLAN.DISPLAY_CURSOR(..., 'ALLSTATS LAST')`, SQL Trace/TKPROF, SQL Monitor, or AWR as licensing/environment permits.
- Bound collections with `LIMIT`; review PGA against worker concurrency.
- For `FORALL SAVE EXCEPTIONS`, process each `SQL%BULK_EXCEPTIONS` entry and define partial-success semantics.
- Base partitioning, indexing, and bulk design on volume evidence, not guesswork.
- Review lock duration and TEMP/undo/redo effects.

## 4. Transactions

- Keep boundaries short and explicit. The transaction owner commits.
- Reusable/private units should not commit unless a documented top-level contract requires it.
- Document read-only, atomic, partial-success, row-commit, restart, and retry semantics.
- `AUTONOMOUS_TRANSACTION` requires strong justification. Verify parent/child consistency and duplicate/orphan audit behavior.
- Order DML consistently to reduce deadlocks.
- Do not use COMMIT/ROLLBACK as a substitute for exception design.
- Ensure all branches leave locks and transaction state consistent.

## 5. Exceptions and observability

- Handle only errors the unit can resolve. Let unexpected errors propagate after safe logging.
- Never convert an unexpected error into success, NULL, 0, or `INTERNAL_ERROR` without an explicit business contract.
- `WHEN OTHERS THEN NULL` is unacceptable except at a documented intentional suppression boundary.
- Use named exceptions/`EXCEPTION_INIT` for stable business failures and `RAISE_APPLICATION_ERROR` from a documented range.
- Log SQLCODE, SQLERRM, `FORMAT_ERROR_BACKTRACE`, safe parameters, process/step, row count, elapsed time, and correlation ID.
- Do not use `DBMS_OUTPUT` as error handling.

## 6. Security

- Bind dynamic values. Never concatenate untrusted input.
- Allowlist object names, sort expressions, and operation codes; use `DBMS_ASSERT` where suitable.
- Apply least privilege. Avoid PUBLIC grants/synonyms for low-level packages.
- Keep secrets out of source/logs. Minimize personal data in telemetry.
- Validate XML/JSON structure and size.
- Review definer/invoker rights and internal API access boundaries.

## 7. Concurrency and integrity

- Model races, stale read-then-update, time-of-check/time-of-use, deadlocks, timeout retries, and concurrent workers.
- Enforce invariants with constraints/unique indexes, not only procedural checks.
- Use atomic updates, state transitions, `FOR UPDATE`, or queue locking intentionally.
- Verify deletion/archive logic against FK and audit retention.
- Test duplicate/rerun behavior and partial bulk failure.

## 8. Datatypes and NLS

- Avoid implicit conversion. Use explicit `TO_DATE`, `TO_CHAR`, `TO_NUMBER`, and `TO_TIMESTAMP` with formats.
- Do not depend on session `NLS_DATE_FORMAT` or decimal settings.
- Prefer `TIMESTAMP`/`TIMESTAMP WITH TIME ZONE` when time semantics require them.
- Choose among `SYSDATE`, `CURRENT_DATE`, `CURRENT_TIMESTAMP`, and `SYSTIMESTAMP` deliberately.
- Test DST transitions, `SESSIONTIMEZONE`, `DBTIMEZONE`, intervals, and wall-clock versus elapsed-time behavior.

## 9. Dynamic SQL

- Prefer static SQL.
- Use `EXECUTE IMMEDIATE` only for genuine dynamic requirements.
- Bind values and strictly control identifiers.
- Document privileges and injection boundaries.
- Do not use dynamic dispatch merely to conceal compile-time dependencies.

## 10. Packages and APIs

- Keep package specs stable and minimal; body holds implementation.
- Constants are safe immutable state; avoid mutable globals.
- `NOCOPY` is only a hint. Review aliasing, partial changes on exception, large records/collections, and OUT semantics.
- Remove dead code, stale comments, obsolete task history, and deployment suffixes.
- Comments explain why, trade-offs, and task/FS references.
- Put output parameters before inputs in public procedures per project convention; mandatory inputs before defaulted inputs; defaults last.
- Use named notation for calls with more than 2-3 parameters.
- Avoid unnecessary overloads and ambiguity.
- Functions return one primary result; use a documented record/collection or procedure for multiple independent outputs.
- Validate inputs before DML/external calls.
- Review package-spec changes for dependent invalidation, compatibility, migration, and rollback.
