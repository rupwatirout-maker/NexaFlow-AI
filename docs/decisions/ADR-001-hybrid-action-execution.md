# ADR-001 — Hybrid AI Action Execution

**Status:** Accepted for MVP design  
**Decision date:** 2026-12-10

## Context

NexaFlow-AI must automate routine business workflows without allowing an LLM to make unrestricted or unsafe business changes.

Clinic and Consultancy workflows include both routine operations and sensitive actions.

## Decision

Adopt a hybrid execution model with deterministic backend risk classification.

### Automatic execution
Low-risk operations and validated medium-risk operations may execute automatically.

Examples:
- FAQ retrieval.
- Service information.
- Availability lookup.
- Eligible booking creation.
- Lead registration.
- Routine follow-up scheduling.
- Policy-compliant customer cancellation.

### Human approval
High-risk operations require an authorized human decision.

Examples:
- Refunds and financial adjustments.
- Policy overrides.
- Exceptional booking changes.
- Sensitive administrative record modifications.

## Rules

1. Risk classification is performed by backend policy code.
2. The LLM cannot set or lower risk levels.
3. Tool names must be registered and allowlisted.
4. Tool arguments must pass Pydantic validation.
5. Authorization is checked independently of AI output.
6. High-risk operations create persisted approval requests.
7. Approval is bound to the exact proposed execution.
8. Material payload changes require new approval.
9. Approved requests are revalidated before execution.
10. Execution and approval transitions are recorded.
11. The customer is not told an operation succeeded until success is confirmed.

## Consequences

Benefits:
- Routine workflows remain automated.
- Sensitive operations receive human oversight.
- Business policy remains deterministic.
- Execution is auditable.
- The LLM has limited authority.

Costs:
- Additional approval and execution state management.
- More database tables and tests.
- Human reviewers may introduce delays.
- Revalidation and idempotency add implementation complexity.

## Alternatives considered

### Fully autonomous execution
Rejected because it grants excessive operational authority to probabilistic model output.

### Human approval for every action
Rejected for the MVP because it removes much of the benefit of routine workflow automation.

## Review conditions

Revisit this decision if real deployment requirements, regulatory obligations or business risk assessments require stricter controls.
