# NexaFlow-AI — Deployment and Environment Guide

**Version:** 1.0  
**Status:** MVP deployment design

## 1. Deployment components

Initial deployment consists of:
- React frontend.
- FastAPI backend.
- PostgreSQL with pgvector.
- Background scheduler.
- LLM provider connection.
- Persistent document storage.

The MVP can run as a modular monolith. Microservices are not required initially.

## 2. Local prerequisites

- Supported Python 3.13.x environment, verified against dependency compatibility.
- Node.js and npm compatible with the selected frontend dependencies.
- PostgreSQL with pgvector available.
- Git.
- Optional Docker for local infrastructure.

Do not assume that the Python `python` and `py` commands resolve to the same interpreter. Verify the chosen virtual environment explicitly.

## 3. Environment configuration

The backend will use a local .env file.

Required configuration categories:

```text
APP_ENV=
APP_SECRET_KEY=
JWT_SECRET_KEY=
DATABASE_URL=
LLM_PROVIDER=
LLM_API_KEY=
LLM_MODEL=
EMBEDDING_MODEL=
CORS_ORIGINS=
```

These are variable names only. Real credentials must never be committed or pasted into public issue trackers.

The repository's .env.example must contain safe placeholder values.

## 4. Database setup

1. Install or start PostgreSQL.
2. Create a dedicated application database.
3. Enable the pgvector extension.
4. Configure a least-privilege application user.
5. Configure DATABASE_URL.
6. Apply versioned database migrations.
7. Verify connectivity and schema.

Backups and restoration must be tested before production use.

## 5. Backend deployment

1. Create and activate a virtual environment.
2. Install pinned backend dependencies.
3. Configure environment variables.
4. Apply database migrations.
5. Run automated tests.
6. Start FastAPI using a production ASGI server.
7. Configure health checks and structured logging.

Do not use development reload mode in production.

## 6. Frontend deployment

1. Install dependencies.
2. Configure the backend API base URL.
3. Build the React application.
4. Serve the production build using an appropriate web server or hosting platform.
5. Configure HTTPS and allowed origins.

Never expose backend secrets through frontend environment variables.

## 7. Background scheduling

Follow-up data must remain in PostgreSQL.

The scheduler must:
- Recover due tasks after restart.
- Claim jobs safely.
- Avoid duplicate processing.
- Apply bounded retries.
- Record failure reasons.
- Respect tenant time zones.

A single-process APScheduler configuration is acceptable only for the corresponding single-process deployment. Multiple workers require safe shared coordination.

## 8. Operational monitoring

Monitor:
- API availability.
- Database connectivity.
- LLM provider failures and latency.
- Tool execution failures.
- Pending approval volume.
- Follow-up processing delays.
- Booking conflicts.
- Application resource usage.

Provide health endpoints without exposing internal credentials or sensitive configuration.

## 9. Deployment security

- HTTPS.
- Secure secret management.
- Least-privilege database access.
- Restricted CORS.
- Rate limiting.
- Safe error responses.
- Database backups.
- Dependency updates.
- Access-controlled logs.
- Document storage access controls.

## 10. Production readiness limitations

The MVP design is not automatically production certified.

Before real customer deployment, review:
- Privacy and applicable legal requirements.
- Healthcare data obligations for real patient information.
- Disaster recovery.
- Backup restoration.
- Monitoring and alerting.
- Security assessment.
- Provider availability and data processing terms.
- Scheduler reliability across replicas.
- Operational support and incident response.
