# Architecture

Status: agreed high-level direction; implementation choices listed below remain open.

```mermaid
flowchart TD
    UI[React / TypeScript / Vite] -->|HTTP: OpenAPI contract| API[FastAPI / Pydantic]
    API --> AUTH[Identity and authorization]
    API --> SERVICES[Document access service]
    API --> ASSIST[Assistant service]
    SERVICES --> DB[(PostgreSQL)]
    API --> RECORDS[Employee records service]
    ASSIST --> RECORDS
    RECORDS --> DB
    ASSIST --> SERVICES
    ASSIST --> RETRIEVE[Authorized document retrieval]
    RETRIEVE --> DB
    ASSIST --> GEN[Generation provider interface]
    GEN --> LOCAL[Local model]
    GEN --> HOSTED[Hosted API]
    INGEST[Explicit document ingestion command] --> EMBED[Embedding provider interface]
    INGEST --> DB
    RETRIEVE --> EMBED
```

## Responsibilities

| Component | Responsibility |
| --- | --- |
| `apps/web` (planned) | Employee interface, routing, typed API calls, and user-visible request states |
| `apps/api` (planned) | Authentication integration, backend authorization, validation, and API contract |
| Backend services | Document access checks, employee record lookups, and assistant orchestration; business rules stay here |
| Database access layer | Parameterized data access and persistence; no arbitrary model-generated SQL |
| PostgreSQL + pgvector | Relational records plus document chunks, source metadata, and vectors |
| Ingestion and retrieval | Chunk documents, create embeddings, maintain source references, and retrieve permitted evidence |
| Provider interfaces | Isolate model-specific requests, responses, capabilities, timeouts, and errors |

Keep one backend application with internal modules. Authorization must cover document and employee record endpoints and assistant access paths; the model is never the authorization authority. Select the identity/session mechanism before implementing login.

## Agreed decisions and tradeoffs

- **React + TypeScript + Vite rather than Next.js:** the internal dashboard has no identified SSR or SEO requirement. This avoids a second application server role while retaining explicit routing and data-fetching choices.
- **FastAPI + Pydantic:** build on Python experience while learning service boundaries, validation, and an OpenAPI contract. A separate frontend/backend requires managing their integration.
- **PostgreSQL + pgvector:** keep relational and vector data in one database. Begin with exact vector search; evaluate approximate indexes only after measurements justify them. RAG itself does not require vector retrieval.
- **One enterprise, read-only workflow:** focus on reliable permissions and evidence-backed answers before adding tenant isolation or mutation risks.
- **Configurable AI providers:** keep generation separate from embeddings. Do not promise identical capabilities or answer quality across providers. Changing embedding models requires compatible query/document embeddings and usually re-embedding the corpus, even if vector dimensions match.
- **Local-first operation:** practice startup, diagnostics, and recovery before selecting public hosting. Docker and GitHub Actions are familiar tools to evaluate when operational tooling is introduced.

## RAG learning sequence

Inspect source documents → choose chunks → generate embeddings → retrieve passages → compose an answer → verify citations against evidence. Compare vector retrieval with a keyword baseline. Use structured queries scoped to the authenticated employee for balances, equipment and tickets. Keep personal records out of the shared document index. A name or ID in a prompt cannot change whose records the service reads.

No agent framework, queue, cache, or specialized search service is selected. Add one only when a concrete requirement or measurement warrants it.

## Open decisions and checkpoints

| Choice | Resolve before |
| --- | --- |
| First employee question, record fields, schema, permission matrix | Database/API implementation |
| Database driver, access library, migration tooling | Database implementation |
| Identity/session mechanism and browser/API security | Authentication implementation |
| Frontend routing, data fetching, test tools | First UI slice |
| Corpus, chunking, embedding model and dimensions | Retrieval implementation |
| Local runtime, generation model, hosted API capability mapping | Live AI integration |
| Document access policy and retrieved-instruction defenses | Retrieval integration |
| Hosting and additional budget | Any public deployment |

Keep future decision records here concise: requirement, alternatives, choice, tradeoff, and evidence. Retrieval evaluation criteria belong in [PLAN.md](PLAN.md), not here.
