# NexaFlow-AI — Database Schema

**Version:** 1.0  
**Status:** Logical schema proposal  
**Database:** PostgreSQL with pgvector

## 1. Conventions

- Primary keys: UUID.
- Timestamps: TIMESTAMPTZ stored in UTC.
- Tenant-owned records: tenant_id UUID.
- Money: NUMERIC with an explicit currency code.
- Status and risk values: controlled enums or validated strings.
- Use created_at and updated_at where lifecycle tracking is needed.
- Do not store secrets or raw authentication tokens in business tables.

The following is a logical schema. Exact SQLAlchemy models and migrations will be implemented and tested in a later stage.

## 2. Core tables

### tenants
- id UUID PK
- name
- tenant_type: clinic or consultancy
- slug UNIQUE
- status
- timezone
- created_at
- updated_at

### users
- id UUID PK
- email UNIQUE
- password_hash
- full_name
- is_active
- created_at
- updated_at

### tenant_memberships
- id UUID PK
- tenant_id FK
- user_id FK
- role
- status
- created_at

Unique constraint: (tenant_id, user_id).

Roles initially:
- owner
- admin
- staff
- viewer

### tenant_configs
- id UUID PK
- tenant_id FK UNIQUE
- business_name
- business_description
- timezone
- operating_hours JSONB
- policy_config JSONB
- escalation_config JSONB
- created_at
- updated_at

Sensitive policies must be validated and versioned. JSONB must not become an uncontrolled substitute for relational data.

### services
- id UUID PK
- tenant_id FK
- name
- description
- duration_minutes
- price NUMERIC nullable
- currency
- is_active
- created_at
- updated_at

### staff
- id UUID PK
- tenant_id FK
- display_name
- role_or_specialty
- is_active
- created_at
- updated_at

### availability
- id UUID PK
- tenant_id FK
- staff_id FK nullable
- service_id FK nullable
- weekday
- start_time
- end_time
- effective_from nullable
- effective_until nullable
- is_active

Availability rules must be interpreted using the tenant's configured time zone.

### customers
- id UUID PK
- tenant_id FK
- full_name
- email nullable
- phone nullable
- created_at
- updated_at

Use appropriate tenant-scoped identity and duplicate-detection rules. Do not assume that an email or phone number is globally unique across all tenants.

### conversations
- id UUID PK
- tenant_id FK
- customer_id FK nullable
- channel
- status
- created_at
- updated_at

### messages
- id UUID PK
- tenant_id FK
- conversation_id FK
- sender_type
- content
- metadata JSONB nullable
- created_at

Avoid storing unnecessary sensitive information in message metadata.

### documents
- id UUID PK
- tenant_id FK
- filename
- content_type
- storage_reference
- checksum
- ingestion_status
- created_by FK
- created_at
- updated_at

Do not store untrusted document paths that allow arbitrary filesystem access.

### document_chunks
- id UUID PK
- tenant_id FK
- document_id FK
- chunk_index
- content
- embedding VECTOR
- metadata JSONB
- created_at

Use an embedding dimension that matches the selected embedding model. Apply tenant filtering to every retrieval query.

### bookings
- id UUID PK
- tenant_id FK
- customer_id FK
- service_id FK
- staff_id FK nullable
- start_at TIMESTAMPTZ
- end_at TIMESTAMPTZ
- status
- created_by
- idempotency_key
- created_at
- updated_at

Recommended statuses:
- pending
- confirmed
- cancelled
- completed
- no_show

Protect against overlapping reservations using appropriate database constraints or transactional locking. A simple availability query is not sufficient under concurrent requests.

### follow_ups
- id UUID PK
- tenant_id FK
- customer_id FK nullable
- booking_id FK nullable
- due_at TIMESTAMPTZ
- timezone
- status
- attempt_count
- last_error
- idempotency_key
- created_at
- updated_at

### tool_executions
- id UUID PK
- tenant_id FK
- conversation_id FK nullable
- tool_name
- risk_level
- status
- validated_input JSONB
- result_summary JSONB nullable
- idempotency_key
- requested_by
- started_at nullable
- completed_at nullable
- created_at

Never persist API keys, passwords or unrestricted secrets in tool payloads.

### approval_requests
- id UUID PK
- tenant_id FK
- execution_id FK UNIQUE
- requested_by FK
- approved_by FK nullable
- status
- reason
- reviewer_comment nullable
- expires_at
- decided_at nullable
- created_at
- updated_at

An approval is bound to one execution. Material payload changes require a new approval.

### audit_logs
- id UUID PK
- tenant_id FK nullable for platform-level events
- actor_type
- actor_id nullable
- action
- resource_type
- resource_id nullable
- outcome
- correlation_id nullable
- metadata JSONB
- created_at

Audit records should be append-only for normal application roles.

## 3. Relationship overview

```mermaid
erDiagram
    TENANTS ||--o{ TENANT_MEMBERSHIPS : has
    USERS ||--o{ TENANT_MEMBERSHIPS : joins
    TENANTS ||--|| TENANT_CONFIGS : configures
    TENANTS ||--o{ SERVICES : offers
    TENANTS ||--o{ STAFF : employs
    TENANTS ||--o{ CUSTOMERS : serves
    TENANTS ||--o{ CONVERSATIONS : owns
    CUSTOMERS ||--o{ CONVERSATIONS : participates
    CONVERSATIONS ||--o{ MESSAGES : contains
    TENANTS ||--o{ DOCUMENTS : owns
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : contains
    CUSTOMERS ||--o{ BOOKINGS : makes
    SERVICES ||--o{ BOOKINGS : selected
    STAFF ||--o{ BOOKINGS : handles
    TENANTS ||--o{ BOOKINGS : owns
    TENANTS ||--o{ TOOL_EXECUTIONS : records
    TOOL_EXECUTIONS ||--o| APPROVAL_REQUESTS : may_require
    TENANTS ||--o{ FOLLOW_UPS : schedules
    TENANTS ||--o{ AUDIT_LOGS : records
```

## 4. Indexes and constraints

Required indexes include:
- tenant_memberships (tenant_id, user_id) UNIQUE
- services (tenant_id, is_active)
- customers (tenant_id, email) where appropriate
- bookings (tenant_id, start_at)
- bookings (tenant_id, staff_id, start_at)
- follow_ups (status, due_at)
- tool_executions (tenant_id, created_at)
- tool_executions (tenant_id, idempotency_key) UNIQUE where non-null
- approval_requests (tenant_id, status, created_at)
- audit_logs (tenant_id, created_at)
- document_chunks vector index appropriate to the selected pgvector operator and retrieval method

Use composite foreign keys or equivalent integrity controls where needed to ensure related records belong to the same tenant.

## 5. Transaction requirements

Booking creation:
1. Begin transaction.
2. Validate tenant-scoped service and customer.
3. Lock or safely claim the relevant resource/slot.
4. Recheck conflicts.
5. Insert booking.
6. Insert audit and related records.
7. Commit.

Approval execution:
1. Load approval and execution within tenant scope.
2. Verify reviewer permission.
3. Verify pending status and expiration.
4. Revalidate the bound payload and current policy.
5. Claim execution exactly once.
6. Execute transactionally where possible.
7. Persist final status and audit outcome.

## 6. Data retention and privacy

- Collect only information needed for business operations.
- Define retention and deletion rules before production use.
- Restrict access to customer contact details.
- Avoid putting sensitive data into application logs.
- Establish backup and restoration procedures.
- Consider applicable privacy and healthcare requirements before using real patient data.

## 7. Implementation note

This document defines the intended logical model. It is not a completed database migration. Schema changes must later be implemented through versioned migrations and verified by integration tests.
