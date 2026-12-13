# Progress

Last updated: 2026-12-14.

## Session record

- Inspected repository: only an untracked `AGENTS.md`, no commits, no code or tooling; configured upstream reported gone. Referenced task skill files are absent.
- Completed initial discovery and agreed on goals, scope, technology direction, and roadmap. Planning documents initialized; no scaffolding or dependency installation performed.
- Hardware check: x86/Intel environment, 8 reported cores at 2.3 GHz, 16 GB RAM, Radeon Pro 5500M (4 GB), and approximately 339 GiB available disk. Exact CPU model unavailable through the restricted check. Local inference performance is unmeasured.

## Milestone evidence

Implementation states: not started / in progress / complete. Understanding states: not assessed / practicing / demonstrated. Record evidence or an unresolved gap independently in each column; generated code or passing tests alone do not prove understanding.

| Milestone | Implementation | Understanding | Evidence / gap |
| --- | --- | --- | --- |
| M1 | In progress | Practicing | Identified employee records for leave balance and policy documents for application steps. The question asks for guidance only. Ticket submission stays outside the read-only MVP. |
| M2 | Not started | Practicing | Identified one-to-many employee sessions, frequent session ID lookups as an index candidate, and row locking for concurrent login and deactivation. Practice foreign keys, rollback and consistent lock ordering. Independent SQL unassessed. |
| M3 | Not started | Practicing | Proposed authentication middleware, revoking all sessions and checking inactive accounts. Practice server-side invalidation, ownership checks and JWT revocation tradeoffs. |
| M4 | Not started | Not assessed | Prior React experience; TypeScript competency not assessed |
| M5 | Not started | Not assessed | Learn RAG from the beginning |
| M6 | Not started | Not assessed | No provider integration or model benchmark |
| M7 | Not started | Not assessed | Prior Docker/GitHub Actions experience; operational understanding not assessed |

Milestone definitions and acceptance criteria live in [PLAN.md](PLAN.md). Update this table with concrete artifacts, test results, independent exercises, and remaining gaps rather than duplicating the plan.

## Current validation

Documentation only. No application tests, lint, or typecheck have run; the prescribed Make targets do not yet exist. Automated testing is new learning for the learner.

## Resume on 2026-12-15

Start with a learner-led design sketch. Ask one question at a time, beginning with “Which columns would you put in the employees table, and what purpose would each serve?” Let the learner propose a design before showing SQL. Work through types, constraints, session relationships and indexes. PostgreSQL-backed sessions remain a proposal.

Return to the [M1 exercise](PLAN.md#first-practical-task) using “I want to take five days off next month. Do I have enough annual leave, and how do I apply?” Finish the expected answer, failure cases, permission matrix and request diagram. Keep the session in planning mode until implementation is requested.
