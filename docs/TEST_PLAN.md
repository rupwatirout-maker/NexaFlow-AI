# NexaFlow-AI — Test Plan

**Version:** 1.0  
**Status:** MVP test strategy  
**Framework:** Pytest

## 1. Objectives

Verify business correctness, security, AI integration boundaries, booking consistency, approval behavior and operational reliability.

Tests must validate actual backend behavior rather than merely checking that endpoints return HTTP 200.

## 2. Test levels

### Unit tests
Test isolated functions and services:
- Risk classification.
- Policy evaluation.
- Pydantic validation.
- Tool registry lookup.
- Booking rules.
- Approval state transitions.
- Idempotency behavior.
- Tenant authorization helpers.

### Integration tests
Test interactions with:
- PostgreSQL.
- SQLAlchemy models.
- FastAPI routes.
- Authentication dependencies.
- Booking transactions.
- Approval persistence.
- RAG retrieval.
- Scheduler persistence.

### End-to-end tests
Verify complete customer workflows for Clinic and Consultancy.

### Security tests
Test cross-tenant access, unauthorized approval, malicious tool arguments and secret leakage.

## 3. Core test scenarios

| ID | Scenario | Expected result |
|---|---|---|
| T-01 | Valid user login | Authenticated response |
| T-02 | Invalid password | Authentication rejected |
| T-03 | User accesses unauthorized tenant | Access denied |
| T-04 | Clinic retrieves Clinic document | Relevant result returned |
| T-05 | Clinic requests Consultancy document | No data returned |
| T-06 | Unknown tool requested by LLM | Rejected |
| T-07 | Invalid tool arguments | Validation failure |
| T-08 | Low-risk FAQ | Answer returned |
| T-09 | Valid booking request | Booking created |
| T-10 | Concurrent booking conflict | Only valid reservation succeeds |
| T-11 | Duplicate idempotency key | No duplicate booking |
| T-12 | Eligible cancellation | Booking cancelled |
| T-13 | High-risk operation | Approval request created |
| T-14 | Unauthorized reviewer | Approval denied |
| T-15 | Expired approval | Execution blocked |
| T-16 | Changed approved payload | Old approval invalid |
| T-17 | Approved operation | Revalidation then execution |
| T-18 | Rejected operation | No business mutation |
| T-19 | Scheduler application restart | Due work recovered |
| T-20 | Duplicate scheduler worker | Follow-up processed once |
| T-21 | LLM provider timeout | Controlled failure response |
| T-22 | Audit event | Correct actor, tenant and outcome recorded |

## 4. AI evaluation

AI tests must distinguish language quality from business correctness.

Evaluate:
- Intent extraction.
- Missing-field detection.
- Correct tool selection.
- Correct structured arguments.
- Grounded answers.
- Refusal or escalation for unsupported requests.
- Resistance to prompt injection.
- No false success claims.

Use mocked LLM responses for deterministic unit tests. Use limited integration tests against the selected provider separately.

## 5. RAG evaluation

Evaluate:
- Correct document retrieval.
- Tenant isolation.
- Relevant chunk ranking.
- No unsupported factual claims.
- Correct handling of missing information.
- Document deletion and re-ingestion behavior.

## 6. Booking concurrency

Run concurrent requests against the same staff/resource and time slot.

Acceptance criteria:
- No overlapping confirmed bookings where overlap is prohibited.
- Transaction conflicts are handled.
- Retry does not create duplicate records.
- Failed transactions do not leave partial business state.

## 7. Approval testing

Test:
- Pending to approved.
- Pending to rejected.
- Pending to expired.
- Unauthorized approval.
- Self-approval restriction.
- Approval replay.
- Payload modification.
- Revalidation failure.
- Execution failure after approval.

## 8. Tenant isolation testing

Create two independent test tenants.

Attempt to access:
- Other tenant customers.
- Other tenant conversations.
- Other tenant documents and chunks.
- Other tenant bookings.
- Other tenant approvals.
- Other tenant audit events.

All unauthorized cross-tenant access must fail.

## 9. Test environments

Use a dedicated test database. Do not run destructive tests against real user data.

Tests must be repeatable and clean up their own test records.

## 10. Definition of done

A feature is not complete merely because the endpoint exists.

It is complete when:
- Validation is implemented.
- Authorization is implemented.
- Business logic is tested.
- Relevant failure paths are tested.
- Audit behavior is verified.
- Documentation matches actual behavior.

Critical tenant isolation, booking consistency and approval tests must pass before MVP acceptance.
