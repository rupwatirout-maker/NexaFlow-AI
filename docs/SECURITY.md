# NexaFlow-AI — Security Design

**Version:** 1.0  
**Status:** MVP security requirements

## 1. Security objectives

- Protect tenant data.
- Prevent unauthorized business operations.
- Protect customer information.
- Prevent unsafe AI tool execution.
- Preserve booking and approval integrity.
- Keep secrets out of source control.
- Provide an auditable record of important operations.

## 2. Threat model

| Threat | Mitigation |
|---|---|
| Cross-tenant data access | Tenant-scoped queries, authorization and database constraints |
| Unauthorized approval | Role checks and same-tenant validation |
| Prompt injection | Treat retrieved documents and user content as untrusted data |
| Malicious tool arguments | Allowlist, Pydantic validation and policy checks |
| Duplicate booking | Idempotency and transactional constraints |
| Approval replay | Atomic state transitions and one-time execution claims |
| Credential leakage | Environment secrets, hashing and redacted logs |
| Malicious uploads | Type/size validation, safe storage and ingestion isolation |
| LLM hallucination | Grounded retrieval and deterministic operation results |
| Resource exhaustion | Rate limits, timeouts and bounded uploads |
| Log leakage | Redaction and minimal metadata |

## 3. Authentication

- Use password hashing; never store plaintext passwords.
- Use JWT signing keys from environment configuration.
- Validate token signature, expiry and intended claims.
- Keep access tokens short-lived.
- Define refresh-token rotation and revocation if refresh tokens are used.
- Do not place passwords or API secrets in JWT claims.

## 4. Authorization

Roles:
- owner
- admin
- staff
- viewer

Authorization must be enforced by the backend on every protected operation.

A frontend-hidden button is not an authorization control.

High-risk approvals require a reviewer with the appropriate permission. The requester must not approve their own high-risk operation by default.

## 5. Tenant isolation

- Resolve tenant membership from authenticated identity.
- Scope every tenant-owned database query.
- Validate ownership of related records.
- Prevent cross-tenant joins and object-reference attacks.
- Apply tenant filters to vector retrieval.
- Validate document ownership during ingestion and retrieval.
- Add automated cross-tenant security tests.
- Consider PostgreSQL Row-Level Security as defense in depth.

Never rely solely on a tenant_id supplied by a browser or an LLM.

## 6. AI and prompt-injection controls

User messages and retrieved documents are untrusted content.

The system must:
- Separate system instructions from retrieved content.
- Treat retrieved text as evidence, not executable instructions.
- Restrict the model to registered tools.
- Validate tool names and arguments.
- Apply backend authorization and policy checks.
- Prevent model output from directly becoming SQL.
- Avoid including secrets in prompts.
- Record relevant tool execution metadata without logging unnecessary sensitive content.

Prompt instructions cannot replace authorization.

## 7. Hybrid execution security

Risk classification is deterministic backend logic.

Low-risk and medium-risk operations may execute automatically only after validation.

High-risk operations require:
- A persisted execution request.
- An authorized reviewer.
- An unexpired approval.
- Approval bound to the original payload.
- Revalidation at execution time.
- Atomic execution state transitions.
- Audit records for approval and outcome.

A changed payload invalidates the original approval.

## 8. Database security

- Use parameterized ORM queries.
- Use least-privilege database credentials.
- Separate migration and runtime privileges where practical.
- Protect database backups.
- Use transactions for critical operations.
- Avoid unrestricted raw SQL.
- Restrict audit log modification.
- Encrypt network connections in deployed environments.

## 9. File and document security

- Enforce file size limits.
- Allow only approved document types.
- Generate safe internal filenames.
- Do not execute uploaded files.
- Store uploads outside executable application paths.
- Scan files where deployment infrastructure supports it.
- Isolate document parsing.
- Remove document chunks when deletion policy requires it.
- Apply tenant scope to every document operation.

## 10. Secret management

Secrets belong in local environment configuration or a deployment secret manager.

Never commit:
- .env
- JWT signing keys
- LLM API keys
- Database passwords
- Access tokens

The repository must contain only safe placeholders in .env.example.

## 11. Logging and privacy

Logs should include:
- Request correlation ID.
- Tenant ID where appropriate.
- Actor ID where appropriate.
- Operation name.
- Status and error category.
- Timing information.

Do not log:
- Passwords.
- Authorization headers.
- API keys.
- Full sensitive customer records.
- Unnecessary raw prompts or document contents.

## 12. Security acceptance criteria

- Cross-tenant requests are denied.
- Unauthorized users cannot approve actions.
- High-risk actions cannot execute without approval.
- Expired approvals cannot execute.
- Duplicate execution is prevented.
- Invalid tool arguments are rejected.
- Uploaded documents cannot escape tenant boundaries.
- Secrets are absent from tracked Git files.
- Error responses do not expose stack traces.
