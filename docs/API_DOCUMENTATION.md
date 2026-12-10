# NexaFlow-AI — API Documentation

**Version:** 1.0  
**Base path:** /api/v1  
**Status:** Proposed API contract

## 1. API conventions

- JSON request and response bodies.
- JWT bearer authentication for protected endpoints.
- Tenant context derived from authenticated membership.
- UUID identifiers.
- UTC timestamps in ISO 8601 format.
- Pydantic request and response schemas.
- Consistent error response structure.

Example authorization header:

```http
Authorization: Bearer <access_token>
```

The placeholder above is documentation only. Never commit real tokens.

## 2. Authentication

### POST /auth/register
Register a user.

### POST /auth/login
Authenticate a user and return access credentials.

### POST /auth/refresh
Refresh an access token if refresh-token support is implemented.

### GET /auth/me
Return the authenticated user's profile and memberships.

Authentication requirements:
- Hash passwords using a suitable password-hashing algorithm.
- Validate account status.
- Keep signing keys in environment configuration.
- Use short-lived access tokens.
- Define token revocation and refresh-token rotation before production.

## 3. Tenant endpoints

### GET /tenants
List tenants accessible to the authenticated user.

### POST /tenants
Create a tenant if the user's role permits it.

### GET /tenants/{tenant_id}
Retrieve an authorized tenant.

### PATCH /tenants/{tenant_id}
Update permitted tenant configuration.

A tenant identifier in a URL is not proof of access. Membership must be checked.

## 4. AI chat

### POST /ai/chat

Example request:

```json
{
  "conversation_id": null,
  "message": "I would like to book a consultation",
  "channel": "web"
}
```

The backend derives tenant and user context from authentication and authorized selection. It must not trust an arbitrary tenant_id supplied by an untrusted client.

Example response:

```json
{
  "conversation_id": "00000000-0000-0000-0000-000000000001",
  "status": "needs_information",
  "message": "Which service would you like to book?",
  "execution_id": null
}
```

Possible statuses:
- answered
- needs_information
- pending_approval
- completed
- failed
- escalated

## 5. Services and availability

### GET /services
List active services for the selected tenant.

### GET /availability
Query available slots.

Example query parameters:
- service_id
- staff_id (optional)
- date
- timezone (validated against tenant policy)

Example response:

```json
{
  "date": "2026-12-15",
  "timezone": "Asia/Kolkata",
  "slots": [
    {
      "start_at": "2026-12-15T10:00:00+05:30",
      "end_at": "2026-12-15T10:30:00+05:30"
    }
  ]
}
```

Availability results are advisory until the booking transaction successfully reserves the slot.

## 6. Booking endpoints

### POST /bookings
Create a booking.

Example request:

```json
{
  "customer_id": "00000000-0000-0000-0000-000000000002",
  "service_id": "00000000-0000-0000-0000-000000000003",
  "staff_id": null,
  "start_at": "2026-12-15T10:00:00+05:30"
}
```

Require an idempotency key for retryable booking creation.

### GET /bookings
List bookings accessible within the tenant.

### GET /bookings/{booking_id}
Retrieve a booking after authorization.

### PATCH /bookings/{booking_id}
Reschedule or update an eligible booking.

### POST /bookings/{booking_id}/cancel
Cancel a booking subject to ownership, permissions and policy.

High-risk exceptions must enter approval rather than execute directly.

## 7. Approval endpoints

### GET /approvals
List approval requests visible to the authorized reviewer.

### GET /approvals/{approval_id}
Retrieve approval details.

### POST /approvals/{approval_id}/approve

Example request:

```json
{
  "reviewer_comment": "Approved after review"
}
```

### POST /approvals/{approval_id}/reject

Example request:

```json
{
  "reviewer_comment": "Does not meet the business policy"
}
```

Approval requirements:
- Authorized reviewer.
- Same tenant.
- Pending request.
- Not expired.
- No unauthorized self-approval.
- Revalidation before execution.
- Atomic state transition.

## 8. Execution endpoints

### GET /executions/{execution_id}
Retrieve execution status.

Possible statuses:
- requested
- pending_approval
- approved
- executing
- completed
- rejected
- expired
- failed

### GET /executions
List authorized executions with pagination and filters.

## 9. Follow-up endpoints

### GET /follow-ups
List authorized follow-ups.

### POST /follow-ups
Create a follow-up.

### PATCH /follow-ups/{follow_up_id}
Update an eligible scheduled follow-up.

### POST /follow-ups/{follow_up_id}/cancel
Cancel a scheduled follow-up.

## 10. Documents and knowledge

### POST /documents
Upload a tenant-authorized document.

### GET /documents
List documents for the selected tenant.

### GET /documents/{document_id}
Retrieve document metadata and ingestion status.

### DELETE /documents/{document_id}
Delete a document and its associated chunks, subject to retention policy.

Document ingestion must validate file type, size and content. Retrieval must always apply tenant scope.

## 11. Audit logs

### GET /audit-logs
Retrieve audit events available to authorized tenant administrators.

Support pagination and filters. Do not expose secrets or unrestricted internal metadata.

## 12. Error contract

Example:

```json
{
  "error": {
    "code": "BOOKING_CONFLICT",
    "message": "The requested time is no longer available.",
    "request_id": "request-correlation-id"
  }
}
```

Expected HTTP status categories:
- 400: invalid request
- 401: unauthenticated
- 403: unauthorized
- 404: resource unavailable or not visible
- 409: conflict or invalid state transition
- 422: schema validation error
- 429: rate limit
- 500: unexpected internal error
- 503: dependency unavailable

## 13. API security

- Authenticate protected requests.
- Authorize every resource operation.
- Enforce tenant scope in database queries.
- Validate every input.
- Apply rate limits to expensive AI and upload endpoints.
- Limit upload size and accepted formats.
- Never expose internal stack traces.
- Do not trust model-generated tool arguments without validation.

## 14. Contract status

These endpoints are proposed contracts, not implemented routes. Request schemas, pagination rules and response models must be finalized alongside their backend services and tests.
