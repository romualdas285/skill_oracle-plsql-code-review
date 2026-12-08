# Required Review Report

Always use this structure. Omit positive findings only in findings-only mode or when the user explicitly requests minimal output.

# Oracle PL/SQL Code Review

## Scope

- Review mode:
- Files/objects reviewed:
- Oracle version/context:
- Related task/requirement:
- Assumptions:
- Missing context or unable-to-verify items:

## Executive summary

State overall assessment, highest-impact risks, deployability, and required follow-up. If no findings exist, say so instead of inventing suggestions.

## Findings

Order findings from highest to lowest severity. Keep unrelated issues separate.

For each finding:

- **Severity:** Blocker, Critical, High, Medium, Low, or Suggestion.
- **Title:**
- **Location:** Object/file, routine, and approximate line/section.
- **Confidence:** Confirmed, likely risk, or assumption-dependent.
- **Issue:**
- **Why it matters:**
- **Evidence:** Quote only the relevant code and explain observed Oracle behavior.
- **Recommendation:** Give a precise implementation change.
- **Example fix:** Include focused Oracle-appropriate code when useful.
- **Test:** Explain how to prove the fix, including failure and rollback cases where relevant.

Add a compact table when practical:

| Severity | Confidence | Location | Finding | Required follow-up |
|---|---|---|---|---|

## Positive findings

Mention only genuinely useful patterns or improvements.

## Questions and assumptions

List requirements, DDL, plans, grants, versions, volume, NLS, scheduler, DB-link, or compatibility facts that remain unresolved.

## Test coverage assessment

- Tests supplied:
- Tests missing:
- Data-volume scenarios:
- Transaction/rerun scenarios:
- Security scenarios:
- Recommended minimum test list:

## Final verdict

Choose exactly one:

- **Approve:** No unresolved correctness or integrity concern.
- **Approve with notes:** Deployable; only non-blocking improvements remain.
- **Changes required:** Correctness, integrity, security, performance-requirement, or deployment findings must be resolved.
- **Block:** A confirmed unsafe defect or critical evidence gap prevents safe validation. State which.

When useful, add a focused patch, a test matrix for normal/failure/retry/concurrency/rollback, and unresolved deployment questions.
