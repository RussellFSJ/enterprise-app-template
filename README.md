# Enterprise Application Template

A learning and portfolio project: a reusable application foundation demonstrated through an internal support assistant for one B2B SaaS enterprise.

The target workflow lets an employee ask their own IT and HR questions, check their own records, verify policy answers against company documents, and find the next step.

## Current state

Planning only. No application, dependencies, database, or runnable checks have been created. Initial target: a local interview demo in 6–8 weeks at roughly two hours per day. Public deployment is deferred.

## Agreed technology direction

- Frontend: React, TypeScript, Vite; Tailwind CSS and shadcn/ui when UI work begins.
- Backend: FastAPI and Pydantic, with an OpenAPI contract.
- Storage: PostgreSQL with pgvector for document retrieval.
- AI: interchangeable local and hosted providers, configured on the backend.

## Project guide

| Document | Owns |
| --- | --- |
| [Goals](docs/GOALS.md) | Business, engineering, learning, and portfolio outcomes |
| [Requirements](docs/REQUIREMENTS.md) | Required behavior, boundaries, and constraints |
| [Architecture](docs/ARCHITECTURE.md) | Component responsibilities, decisions, and open choices |
| [Plan](docs/PLAN.md) | Dependency-ordered milestones and acceptance criteria |
| [Progress](docs/PROGRESS.md) | Implementation evidence and demonstrated understanding |

Read the document relevant to the task instead of loading all documentation. Follow [AGENTS.md](AGENTS.md) for repository rules. Its referenced task skills are currently absent.

The prescribed `make lint`, `make typecheck`, and `make test` commands are not implemented yet. Startup and validation instructions will be added when executable tooling exists.
