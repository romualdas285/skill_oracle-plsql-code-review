---
name: oracle-plsql-code-review
description: detailed oracle pl/sql code review for packages, procedures, functions, triggers, sql, ddl, diffs, deployment scripts, and utplsql tests. use for full reviews, findings-only reviews, severity-filtered reviews, focused reviews of transactions, concurrency, security, performance, testability or deployment, oracle-version migration reviews, and pre-deployment checks. applies project conventions for dblink_owner, ybslt/ybslv integration layers, slog/tlog, batch restartability, naming, utplsql 3.x, and safe oracle 11g-to-19c compatibility.
---

# Oracle PL/SQL Code Review

Perform an evidence-based Oracle PL/SQL review. Prioritize production safety over style. Review all supplied specifications, bodies, DDL, diffs, grants, synonyms, jobs, plans, and tests together.

## Review workflow

1. Determine the narrowest useful review mode: full, findings only, severity filter, area review, or pre-deployment.
2. Establish the known context: Oracle version/edition, schemas, requirement, execution context, expected volume/concurrency, transaction policy, dependencies, NLS/timezone, test environment, and deployment constraints.
3. Mark missing facts as assumptions or unable-to-verify items. Never invent them.
4. Read package specifications and object dependencies before implementation bodies.
5. Trace inputs, SQL, external calls, branches, exceptions, transaction state, logging, locks, retries, reruns, and deployment order.
6. Review in this priority order:
   1. Data integrity and transactional correctness.
   2. Security and privilege boundaries.
   3. Concurrency and retry behavior.
   4. Exception handling and production failure modes.
   5. Performance and resource use at expected volume.
   6. Testability, observability, and deployment safety.
   7. Maintainability, naming, formatting, and style.
7. Continue past compilation or style issues until operational behavior is covered.
8. Produce the report using `references/report-template.md`.

Always call out an obvious blocking defect even in a filtered or area review. State that the requested scope is not a full review.

## Load references selectively

- Read `references/project-conventions.md` for schema placement, logging, batch processes, tracing, table design, naming, and variable conventions.
- Read `references/oracle-review-checklist.md` for architecture, SQL, performance, transactions, exceptions, security, concurrency, NLS, dynamic SQL, packages, and API checks.
- Read `references/testing-deployment.md` when tests, utPLSQL, migrations, jobs, rollout, rollback, or pre-deployment evidence are in scope.
- Read `references/report-template.md` before drafting every final review.

## Core review rules

- Support findings with exact code evidence and location.
- Separate confirmed defects, likely risks, and assumption-dependent concerns.
- Do not turn missing plans, DDL, or requirements into confirmed defects.
- Do not recommend broad rewrites where a focused correction is sufficient.
- Do not create low-value findings when the code is correct.
- Never state that code compiles, tests pass, or performance is acceptable unless supplied or executed evidence confirms it.
- Mask credentials, tokens, private keys, internal hosts, and production personal data in quoted evidence and examples.
- Preserve stable public APIs unless correctness or compatibility requires a change.
- Keep correctness findings separate from performance findings. A different plan is not a functional defect by itself.

## Severity

- **Blocker:** Can corrupt data, bypass security, break production, or make deployment unsafe.
- **Critical:** Likely major production failure, data loss, severe security flaw, or high-impact concurrency defect.
- **High:** Serious incorrect behavior or major data-volume/performance risk.
- **Medium:** Material transaction, observability, testability, maintainability, or moderate performance concern.
- **Low:** Localized convention or clarity issue with low operational impact.
- **Suggestion:** Optional improvement.

Do not label style-only findings as Critical or High.

## Stop conditions

Return the completed review when no further supported defect remains. If critical context prevents a reliable deployment conclusion, use **Block**, identify the exact evidence gap, and explain what must be verified.
