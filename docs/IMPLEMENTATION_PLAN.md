# NexaFlow-AI — Implementation Plan

**Version:** 1.0  
**Status:** Proposed sequence after design approval

## Stage 1 — Project foundation
- Verify Python environment.
- Configure dependency management.
- Configure application settings.
- Establish database connectivity.
- Add health endpoint.
- Establish test configuration.

Exit criteria: backend starts and connects to the test database.

## Stage 2 — Database and tenant foundation
- SQLAlchemy base and session.
- Tenant and user models.
- Tenant membership.
- Database migrations.
- Tenant-scoped repository patterns.
- Authentication and authorization.

Exit criteria: authenticated users can access only authorized tenants.

## Stage 3 — Business services and tools
- Services and staff.
- Availability rules.
- Booking service.
- Cancellation and rescheduling.
- Tool registry.
- Pydantic tool schemas.
- Idempotency and transactions.

Exit criteria: deterministic business operations work without an LLM.

## Stage 4 — Hybrid execution
- Risk policy.
- Execution records.
- Approval requests.
- Approval service.
- Reviewer permissions.
- Revalidation and atomic state transitions.
- Audit events.

Exit criteria: low/medium actions execute after validation; high-risk actions require approval.

## Stage 5 — RAG
- Document upload.
- Safe extraction.
- Chunking.
- Embeddings.
- pgvector storage.
- Tenant-scoped retrieval.
- Retrieval tests.

Exit criteria: tenant-specific questions retrieve relevant approved content.

## Stage 6 — AI orchestration
- LLM provider adapter.
- Prompt construction.
- Tool calling.
- Missing-information handling.
- RAG integration.
- Timeout and failure handling.

Exit criteria: AI can request approved tools without bypassing backend controls.

## Stage 7 — Follow-up processing
- Persisted follow-up records.
- APScheduler integration.
- Safe job claiming.
- Retry and failure state.
- Restart recovery.

Exit criteria: due follow-ups are processed without duplicate execution.

## Stage 8 — Frontend
- Authentication screens.
- Tenant selection.
- Chat interface.
- Booking views.
- Approval queue.
- Execution history.
- Dashboard.

Exit criteria: frontend can demonstrate the end-to-end workflow.

## Stage 9 — Verification
- Unit tests.
- Integration tests.
- End-to-end tests.
- Cross-tenant security tests.
- Booking concurrency tests.
- Approval lifecycle tests.
- Documentation reconciliation.

Exit criteria: critical acceptance criteria in TEST_PLAN.md pass.

## Engineering rule

Do not implement all stages at once. Each stage must have a clear scope, verification commands, tests and a Git commit.

Documentation must be updated when implementation decisions materially change.
