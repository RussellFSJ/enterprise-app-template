# Requirements

## Users and workflow

Employees at one enterprise use the assistant directly for their own IT and HR questions.

1. An employee signs in and asks a question.
2. The backend retrieves permitted policy passages, the signed-in employee’s own records, or both, depending on the question.
3. The assistant identifies personal facts separately, cites any relevant passages and explains any documented next steps.
4. The employee can open the cited sources to check the guidance.

## Functional requirements

- F1: Authenticate employees and enforce record access in the backend, including direct API requests. Define the concrete permission matrix before implementation.
- F2: Provide read-only access to permitted IT guides and HR policies using synthetic data. Handle missing records and invalid requests without exposing unauthorized data.
- F3: Ingest a curated Markdown corpus repeatably; retain document identity, source references, and chunk metadata. Support refreshed source content without duplicate active chunks.
- F4: Retrieve document evidence using PostgreSQL/pgvector; compare against a keyword baseline. Filter access before evidence reaches the model.
- F5: Produce answers with inspectable citations. Express uncertainty when evidence is insufficient. Evaluate citation support, not just citation presence.
- F6: Distinguish general guidance from personal facts. A leave policy alone cannot establish an employee’s remaining leave balance. If a lookup fails, report the missing information and avoid guessing.
- F7: Configure local or hosted generation providers without changing the frontend or business rules. Configure embedding providers independently; never silently fall back to hosted processing.
- F8: Show loading, empty, and failure states. A model timeout or unavailable provider must yield an explicit failure rather than a fabricated answer.
- F9: Employees can read only their own leave balances, assigned equipment, and support tickets. Derive identity from the authenticated session or token. Enforce ownership for lists, individual records, and assistant requests before sending data to a model.

## Quality and operational requirements

- Validate request/response data and maintain an OpenAPI contract.
- Use database constraints and migrations for schema changes; never hardcode secrets or expose provider credentials in the frontend.
- Treat retrieved text as untrusted evidence, not authority to change instructions or permissions. The model cannot execute arbitrary SQL or change employee records.
- Add automated checks with each feature, including permission failures and AI evaluation fixtures.
- Provide reproducible local startup, health checks, structured logs without secrets or full sensitive payloads, and a practiced backup/restore procedure.
- Record retrieval quality, answer quality, latency, errors, and resource use separately. Milestone thresholds live in [PLAN.md](PLAN.md).

## Constraints and exclusions

- Budget: no additional spending initially. Hosted API usage requires checking available credits or explicitly revisiting the budget; do not assume a subscription covers application API calls.
- Local-first on the existing Intel Mac with 16 GB RAM. Benchmark model suitability before committing to a model.
- No application scaffolding or dependency installation during the initial planning session.
- Discuss significant architectural decisions before implementing them. Introduce complexity only for a demonstrated need.
- Defer record updates, multiple tenant workspaces, live IT and HR integrations, arbitrary uploads, autonomous actions, public deployment, microservices, Kubernetes, and a separate vector database.

Behavior and permission details will be refined through the first scenario exercise before code is written.
