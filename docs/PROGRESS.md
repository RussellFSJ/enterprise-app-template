# Progress

Last updated: 2026-12-28.

## Session record

- Inspected repository: only an untracked `AGENTS.md`, no commits, no code or tooling; configured upstream reported gone. Referenced task skill files are absent.
- Completed initial discovery and agreed on goals, scope, technology direction, and roadmap. Planning documents initialized; no scaffolding or dependency installation performed.
- Hardware check: x86/Intel environment, 8 reported cores at 2.3 GHz, 16 GB RAM, Radeon Pro 5500M (4 GB), and approximately 339 GiB available disk. Exact CPU model unavailable through the restricted check. Local inference performance is unmeasured.

## Milestone evidence

Implementation states: not started / in progress / complete. Understanding states: not assessed / practicing / demonstrated. Record evidence or an unresolved gap independently in each column; generated code or passing tests alone do not prove understanding.

| Milestone | Implementation | Understanding | Evidence / gap |
| --- | --- | --- | --- |
| M1 | In progress | Practicing | Identified employee records for leave balance and policy documents for application steps. The question asks for guidance only. Ticket submission stays outside the read-only MVP. |
| M2 | Not started | Practicing | Chose composite keys, explained selectivity and proposed rolling back approval and audit writes together. Wrote a join with syntax corrections and a valid employee index. Still to execute SQL, demonstrate rollback and interpret a plan independently. |
| M3 | Not started | Practicing | Identified all four session checks and proposed revoking every session on deactivation. Revisit token theft versus a leaked hash, ownership checks and JWT revocation tradeoffs. |
| M4 | Not started | Not assessed | Prior React experience; TypeScript competency not assessed |
| M5 | Not started | Not assessed | Learn RAG from the beginning |
| M6 | Not started | Not assessed | No provider integration or model benchmark |
| M7 | Not started | Not assessed | Prior Docker/GitHub Actions experience; operational understanding not assessed |

Milestone definitions and acceptance criteria live in [PLAN.md](PLAN.md). Update this table with concrete artifacts, test results, independent exercises, and remaining gaps rather than duplicating the plan.

## Current validation

Documentation only. No application tests, lint, or typecheck have run; the prescribed Make targets do not yet exist. Automated testing is new learning for the learner.

## Design practice on 2026-12-28

- Proposed a self-referencing `manager_id`, a department foreign key and a many-to-many relationship between employees and authorization roles. Distinguished job titles from permissions.
- Chose `(employee_id, leave_type_id, year)` for annual entitlements. Proposed storing deductible business days per application and deriving usage from approved records. Practiced constraints, defaults, approval permissions and concurrent status changes. Approval workflows remain outside the read-only MVP.
- Explored PostgreSQL-backed sessions. Check the token hash, expiry, revocation and employee activity on each request. Reviewed how the browser holds the original token and the database stores its hash. Session design remains provisional.
- Discussed a unique index on `token_hash`, a partial index on `employee_id` where `revoked_at IS NULL`, and a regular index on `expires_at` for scheduled cleanup. Practiced choosing indexes by query and selectivity. No indexes were created or benchmarked.

## Resume with the unanswered query plan exercise

Introduced `EXPLAIN` and `EXPLAIN ANALYZE`. Show this illustrative plan and ask one question at a time. Let the learner interpret it before giving hints.

```text
Seq Scan on sessions
  (actual time=0.015..850.230 rows=1 loops=1)
  Filter: (token_hash = 'abc123')
  Rows Removed by Filter: 9999999
```

First ask “How did PostgreSQL find the matching session?” Then ask “What would you investigate first to improve performance?”

Return to the [M1 exercise](PLAN.md#first-practical-task) using “I want to take five days off next month. Do I have enough annual leave, and how do I apply?” Finish the expected answer, failure cases, permission matrix and request diagram. Keep the session in planning mode until implementation is requested.
