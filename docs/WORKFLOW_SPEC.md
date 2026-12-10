# NexaFlow-AI — Business Workflow Specification

**Version:** 1.0  
**Status:** MVP design

## 1. Shared workflow

```mermaid
flowchart TD
    A[Customer Enquiry] --> B[Authenticate and Resolve Tenant]
    B --> C[Load Tenant Configuration]
    C --> D[AI Intent Interpretation]
    D --> E{Need Knowledge Retrieval?}
    E -->|Yes| F[Tenant-Scoped RAG]
    E -->|No| G[Prepare Response or Tool Request]
    F --> G
    G --> H{Tool Requested?}
    H -->|No| I[Return Answer]
    H -->|Yes| J[Validate Tool and Input]
    J --> K[Check Identity and Business Policy]
    K --> L{Risk Level}
    L -->|Low or Medium| M[Execute Validated Tool]
    L -->|High| N[Create Approval Request]
    N --> O{Authorized Human Decision}
    O -->|Reject| P[Record Rejection]
    O -->|Approve| Q[Revalidate Request]
    Q --> M
    M --> R[Persist Result and Audit]
    R --> S[Return Actual Status]
```

## 2. Clinic workflow

### Information request
1. Customer asks about services or operating hours.
2. Backend resolves Clinic tenant.
3. RAG retrieves approved clinic information.
4. AI generates an answer grounded in retrieved content.
5. Response includes available source information where possible.

### Appointment request
1. Customer requests an appointment.
2. AI extracts service, preferred date and other required details.
3. Backend checks missing fields.
4. Customer supplies missing information.
5. Availability service checks eligible slots.
6. Customer confirms the selected slot.
7. Booking service rechecks availability.
8. Database transaction creates the booking.
9. Audit event and follow-up record are persisted.
10. Customer receives the confirmed booking result.

### Cancellation
1. Customer provides booking reference or verified identity context.
2. Backend checks booking ownership.
3. Cancellation policy is evaluated.
4. Eligible routine cancellations execute automatically.
5. Policy exceptions require human approval.
6. Status and audit event are persisted.

### Medical escalation
Medical diagnosis, prescriptions and urgent clinical decisions are not automated. The system must provide an appropriate escalation path and must not invent clinical advice.

## 3. Consultancy workflow

### Service enquiry
1. Customer asks about services.
2. Consultancy tenant is resolved.
3. RAG retrieves approved service information.
4. AI answers using retrieved content.

### Lead registration
1. Customer expresses interest.
2. AI collects required contact and service details.
3. Backend validates the fields.
4. Lead service creates the lead.
5. Follow-up may be scheduled according to tenant policy.
6. Audit and execution records are persisted.

### Consultation booking
1. Customer selects a service and preferred time.
2. Availability service checks the slot.
3. Customer confirms.
4. Booking service revalidates and creates the consultation.
5. Follow-up and audit records are saved.

## 4. Hybrid risk policy

Risk levels are assigned by backend policy, not by the LLM.

| Action | Default policy |
|---|---|
| FAQ retrieval | Low |
| Service information | Low |
| Availability lookup | Low |
| New lead registration | Medium |
| Routine appointment creation | Medium |
| Routine rescheduling | Medium |
| Eligible customer cancellation | Medium |
| Follow-up scheduling | Medium |
| Policy override | High |
| Refund or financial adjustment | High |
| Exceptional record modification | High |

Tenant-specific policy may increase restrictions. It must not allow the LLM to bypass platform security rules.

## 5. Approval lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Approved: Authorized reviewer approves
    Pending --> Rejected: Authorized reviewer rejects
    Pending --> Expired: Deadline passes
    Approved --> Executing: Revalidation succeeds
    Approved --> Failed: Revalidation or execution fails
    Executing --> Completed: Operation succeeds
    Executing --> Failed: Operation fails
```

Approval must be bound to the specific execution request and its validated payload.

If material parameters change, the previous approval is invalid and a new approval is required.

## 6. Follow-up lifecycle

A follow-up record contains:
- Tenant.
- Related customer or booking.
- Due time in UTC.
- Time zone used for business scheduling.
- Status.
- Attempt count.
- Last error category.
- Idempotency reference.

Suggested statuses:
- scheduled
- processing
- completed
- failed
- cancelled

The scheduler must recover due work after restart. Duplicate workers must not send or process the same follow-up concurrently.

## 7. Customer-visible statuses

The system must distinguish:
- Answered.
- Missing information.
- Pending approval.
- Rejected.
- Executing.
- Completed.
- Failed.
- Escalated.

A pending approval is never represented as a completed booking or successful operation.
