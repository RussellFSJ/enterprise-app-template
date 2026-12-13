# Plan

Target: an interview-ready local workflow in 6–8 weeks at roughly two hours per day. Dates are estimates, not completion claims. Reduce scope before sacrificing comprehension, security checks, or evaluation.

Implementation completion and demonstrated understanding are independent gates, tracked in [PROGRESS.md](PROGRESS.md). For each understanding checkpoint, explain the result and complete a small independent change or debugging exercise before assistance fills gaps.

| Milestone / target | Implementation acceptance | Understanding checkpoint |
| --- | --- | --- |
| M1 — Workflow/design; week 1 | One concrete scenario, expected answer, failure cases, permission matrix, data-model sketch, and request diagram reviewed; resolve required open decisions | Explain the business problem, request boundaries, and excluded complexity |
| M2 — Database; weeks 1–2; after M1 | Migrations create schema from empty state; repeatable synthetic data for two employees with distinct balances, equipment and tickets; constraints reject invalid relationships; rollback exercise succeeds | Write a join, demonstrate a transaction rollback, and explain a constraint and an index |
| M3 — Secure API; weeks 2–3; after M2 | Resolve identity/session design; validated document and personal record endpoints; tests cover unauthenticated, forbidden, permitted, missing, and invalid requests; each employee sees only their own records across all three categories, including direct requests for another employee’s record ID. OpenAPI matches behavior | Trace a request; explain why React visibility cannot enforce authorization; diagnose a permission failure |
| M4 — UI vertical slice; weeks 3–4; after M3 | Sign in and view own balance, equipment and tickets and read a permitted guide; loading, empty, and failure states work; one automated browser journey passes | Implement a small TypeScript feature and diagnose an API/interface mismatch |
| M5 — Retrieval; weeks 4–5; after M3, integrate after M4 | Repeatable Markdown ingestion with source references; updates avoid duplicate active chunks; compare keyword/vector search on 20 fixed questions; relevant evidence appears in top five results for at least 80%; test document-access filtering | Explain chunking, embeddings, similarity, embedding compatibility, and a retrieval failure |
| M6 — Grounded assistant; weeks 5–6; after M4/M5 | Live-model workflow; at least 80% of 20 supported answers pass correctness/citation rubric; five unsupported questions yield uncertainty; one answer combines policy evidence with the correct personal balance. Requests for another employee’s data expose no restricted records or passages in model input or output; timeout and retrieved-instruction tests pass; verify provider boundary | Distinguish retrieved evidence from generated claims; diagnose a bad answer; explain provider-switch and trust-boundary tradeoffs |
| M7 — Operation/portfolio; weeks 7–8; after M6 | Fresh-start instructions verified; lint/typecheck/test pass in CI; health checks/logs work; backup/restore and injected-failure diagnosis demonstrated; demo, benchmark, and limitations recorded | Reproduce a diagnostic exercise and explain a measured bottleneck, recovery, and justified scaling step |

## Evaluation rules

- Define questions, expected evidence, access cases, and rubrics before tuning. Keep development examples separate from the fixed evaluation set; report changes to the set.
- A supported answer passes only if its material claims are correct, its citations support those claims, and any suggested steps follow the cited guidance. Record failures, not just an aggregate score.
- Small fixtures demonstrate behavior, not general reliability. Citation presence and fluent wording are insufficient.
- Provider boundary verification includes a deterministic test double and one real model. Validate a second real provider before claiming live switching works; hosted access remains budget-dependent. Test doubles do not count as AI-quality evidence.
- Record embedding and generation model versions, configuration, corpus version, and hardware for reproducible evaluation.
- Establish a repeatable local workload; record dataset size, concurrency, latency, errors, and memory. Agree on performance targets after the first baseline. Do not infer production capacity from laptop results.
- Add tests and usable diagnostics with features. M7 consolidates operational evidence; it is not the start of testing.

## Risks and scope controls

| Risk | Response |
| --- | --- |
| Too many new concepts within the timeline | Keep one workflow; use independent checkpoints; defer optional features |
| Intel CPU inference is too slow or inaccurate | Benchmark a small local model before selection; consider hosted access only within an agreed budget |
| Unauthorized records leak through assistant paths | Test direct API and service access, retrieval filtering, and model context boundaries |
| Fluent but unsupported answers | Evaluate retrieval separately; inspect evidence; test unsupported questions and malicious retrieved instructions |
| Premature abstractions or scaling infrastructure | Extract reuse from working features; measure before optimizing |

## First practical task

Before scaffolding, write one employee question. For example, “How do I request annual leave?” Identify the trusted policy, permissions, expected answer, and failure cases. Extend the scenario with “How many days do I have left?” Identify the source of that fact and how the backend determines whose balance to return. Draw the browser → API → service → database/model path and sketch the tables. Review the reasoning together; agree on data scope and permissions before implementation.
