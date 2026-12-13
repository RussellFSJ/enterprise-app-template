# Agent Instructions

## Architecture

- Frontend: apps/web
- Backend: apps/api
- Database: PostgreSQL
- API contract: OpenAPI

## Rules

- Reuse existing components before creating new ones.
- Keep business logic in the service layer.
- Use migrations for database schema changes.
- Never hardcode secrets.
- Enforce authorization on the backend.
- Avoid introducing unnecessary dependencies.
- Do not modify unrelated files.

## Validation

- make lint
- make typecheck
- make test

## Task-specific instructions

- Backend: .agents/skills/backend/SKILL.md
- Frontend: .agents/skills/frontend/SKILL.md
- Database: .agents/skills/database/SKILL.md
- Testing: .agents/skills/testing/SKILL.md

Read only the instructions relevant to the task.
