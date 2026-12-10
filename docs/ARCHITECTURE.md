# NexaFlow-AI — System Architecture

**Version:** 1.0  
**Status:** MVP design

## 1. Architecture overview

NexaFlow-AI follows a modular backend architecture with a React frontend, FastAPI API layer, application services, PostgreSQL persistence, vector retrieval and background scheduling.

The architecture separates AI reasoning from deterministic business execution.

## 2. Technology stack

| Layer | Technology |
|---|---|
| Backend language | Python |
| API framework | FastAPI |
| Data validation | Pydantic |
| ORM | SQLAlchemy |
| Database | PostgreSQL |
| Vector search | pgvector |
| Authentication | JWT |
| AI integration | LLM provider with tool-calling support |
| Background scheduling | APScheduler |
| Backend tests | Pytest |
| Frontend | React |
| Frontend styling | Tailwind CSS |
| Frontend tooling | Vite |
| Version control | Git |

Exact library versions and a supported Python version must be verified during implementation before dependencies are locked.

## 3. Logical architecture

```mermaid
flowchart TD
    C[Customer] --> UI[React Frontend]
    UI --> API[FastAPI API Layer]
    API --> AUTH[Authentication and Tenant Context]
    AUTH --> ORCH[AI Orchestrator]
    ORCH --> RAG[RAG Retrieval Service]
    ORCH --> REG[Tool Registry]
    REG --> POLICY[Policy and Risk Service]
    POLICY --> EXEC[Execution Service]
    EXEC --> BIZ[Booking and Business Services]
    POLICY --> APPROVAL[Approval Service]
    APPROVAL --> EXEC
    BIZ --> DB[(PostgreSQL and pgvector)]
    RAG --> DB
    EXEC --> AUDIT[Audit Service]
    AUDIT --> DB
    SCHED[APScheduler] --> FOLLOW[Follow-up Service]
    FOLLOW --> DB
    API --> OBS[Telemetry and Monitoring]
```

## 4. Request lifecycle

1. A customer sends a message.
2. FastAPI authenticates the request.
3. The backend resolves the authorized tenant context.
4. The orchestrator receives the message and permitted context.
5. The AI interprets intent and may request an approved tool.
6. RAG retrieves relevant tenant-specific documents when required.
7. The backend validates the tool name and Pydantic input.
8. The policy service determines the action risk.
9. Low- and medium-risk actions proceed through validation.
10. High-risk actions create pending approval requests.
11. The execution service invokes the appropriate business service.
12. Database operations run inside appropriate transactions.
13. Execution and audit records are persisted.
14. The API returns the actual operation status.

## 5. Component responsibilities

### API layer
- HTTP endpoints.
- Request and response validation.
- Authentication dependencies.
- Tenant context.
- API-level error handling.

### AI orchestrator
- Prompt construction.
- LLM communication.
- Tool-call interpretation.
- Conversation coordination.
- Handling missing information.

The orchestrator cannot directly execute SQL or bypass business services.

### RAG service
- Document ingestion.
- Text extraction and chunking.
- Embedding generation.
- Tenant-scoped retrieval.
- Retrieval metadata and source tracking.

### Tool registry
- Approved tool definitions.
- Tool names and descriptions.
- Pydantic input schemas.
- Mapping tools to backend service functions.

### Policy service
- Action risk classification.
- Tenant policy enforcement.
- Permission checks.
- Approval requirements.

### Execution service
- Validated tool dispatch.
- Idempotency.
- Transaction coordination.
- Execution result persistence.

### Approval service
- Approval request creation.
- Authorized reviewer checks.
- Approval and rejection.
- Expiration.
- Revalidation before execution.

### Business services
- Availability.
- Booking creation.
- Booking updates and cancellation.
- Lead management.
- Follow-up management.

### Audit service
- Actor and tenant identity.
- Action and resource information.
- Approval history.
- Execution outcome.
- Timestamps.

### Scheduler
- Finds due follow-up records.
- Claims work safely.
- Processes eligible jobs.
- Records success or failure.
- Supports retry rules.

## 6. Multi-tenancy model

The MVP uses shared application infrastructure and shared PostgreSQL tables with tenant identifiers.

Every tenant-owned record must have a tenant_id.

Every data access must be scoped to the authenticated tenant. Tenant IDs supplied in request bodies must never be trusted as authorization.

Tenant context must originate from authenticated membership or an authorized platform-level operation.

Use database constraints and, where appropriate, PostgreSQL Row-Level Security as additional defense in depth.

## 7. AI execution boundary

The LLM may:
- Interpret customer intent.
- Ask for missing information.
- Retrieve approved knowledge through RAG.
- Request a registered tool call.

The LLM may not:
- Execute SQL.
- Set its own authorization.
- Change risk classifications.
- Approve requests.
- Bypass business policies.
- Claim an operation succeeded without a successful backend result.

## 8. Booking consistency

Booking operations must:
- Validate the tenant and service.
- Validate staff or resource availability.
- Check the booking time and business hours.
- Prevent overlapping bookings.
- Use transactions.
- Enforce suitable database constraints.
- Use idempotency for retryable creation requests.

Application-level availability checks alone are insufficient to prevent race conditions. The final reservation must be protected by database-level consistency controls.

## 9. Background processing

Follow-up jobs must be stored in PostgreSQL.

APScheduler acts as a scheduler and worker trigger, not as the only storage for scheduled tasks.

The system must recover due jobs after restart, prevent duplicate processing and record execution outcomes.

For multiple application workers or replicas, use a database-backed claiming or locking strategy. Do not assume that a single in-memory scheduler is safe across multiple processes.

## 10. Failure handling

Expected failure categories:

- Invalid input.
- Authentication failure.
- Tenant authorization failure.
- Missing knowledge.
- LLM timeout or provider failure.
- Tool validation failure.
- Booking conflict.
- Approval expiration.
- Database failure.
- Scheduler failure.

Failures must produce explicit statuses and structured logs. Do not expose internal stack traces, secrets or sensitive customer details to clients.

## 11. Architectural decisions

- Shared platform with tenant isolation.
- PostgreSQL as the system of record.
- pgvector for initial vector retrieval.
- Deterministic Python business services.
- Hybrid risk-based execution.
- Persistent follow-up records.
- Modular monolith for the MVP rather than microservices.

## 12. Deployment boundary

The initial deployment may use one backend application, one frontend application and one PostgreSQL instance.

The architecture should keep module boundaries clear so that services can be separated later if real scaling requirements justify it.
