# LMS MVP Architecture Plan

**Status:** Approved  
**Source PRD:** [Subscription-Based LMS MVP PRD](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS676/pages/622593)  
**Architecture page:** [LMS MVP Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS676/pages/164039)  
**Project:** Lms

## 1. Scope and architecture principles

This plan implements the approved subscription-based LMS MVP for approximately 1,000 registered learners. It supports learner registration and authentication, a public course catalog, paid access controlled by recurring subscriptions, video/text/downloadable lessons, basic multiple-choice quizzes, progress tracking, learner dashboards, administrator course/content management, transactional notifications, and GDPR workflows.

The system is a modular monolith: one deployable API with explicit domain modules and a separate web UI boundary. This minimizes operational complexity for the MVP while preserving clear seams for future workers or services. The application server never stores card data and does not serve large video files directly.

Primary principles:
- Enforce authorization and course entitlement on the server for every protected operation.
- Keep payment-provider state synchronized through verified, idempotent webhooks.
- Prefer managed services for PostgreSQL, Redis, object storage, email, and video delivery.
- Use UTC timestamps, UUID identifiers, migrations, backups, observability, and reproducible container builds.
- Minimize personal data and make retention, export, deletion, and consent behavior explicit.

## 2. Technology stack

### Application
- Python 3.12.
- FastAPI with Pydantic v2 for typed HTTP APIs, validation, OpenAPI, and dependency injection.
- SQLAlchemy 2.x with async PostgreSQL driver (`asyncpg`) and Alembic migrations.
- PostgreSQL 16 as the system of record.
- Redis for rate limiting, short-lived cache, distributed locks, and job coordination; no critical data exists only in Redis.
- Celery/Dramatiq-style worker boundary for email, media processing callbacks, exports, and retries.
- Argon2id for password hashing; cryptographic random tokens for email verification and password reset.
- Stripe Checkout/Billing for monthly and annual recurring subscriptions and customer portal access.
- S3-compatible object storage for thumbnails, downloadable resources, and private uploads.
- Managed video provider (Mux/Vimeo equivalent) for transcoding and playback; provider signed playback is used.
- Transactional email provider for verification, reset, billing, cancellation, and access-loss notices.

### Web and delivery
The production client should be a responsive TypeScript/Next.js web application consuming the versioned FastAPI API. It must provide accessible keyboard navigation, semantic HTML, captions when available, responsive layouts, and clear loading/error states. A CDN and HTTPS reverse proxy sit in front of the web and API containers. The initial repository contains the backend foundation and can add the web client without changing domain boundaries.

### Operations
- Docker multi-stage images, non-root runtime, and immutable version tags.
- Managed container runtime, managed PostgreSQL, managed Redis, object storage/CDN, and external payment/video/email providers.
- Secret manager/environment injection; never commit credentials.
- Structured JSON logs, error tracking, metrics, health/readiness endpoints, and provider webhook monitoring.

## 3. Repository and folder structure

```text
.
├── app/
│   ├── main.py                 # FastAPI application entry point
│   ├── core/                   # settings, security, logging, dependencies
│   ├── api/v1/                 # routers and request/response schemas
│   │   ├── auth.py
│   │   ├── catalog.py
│   │   ├── learning.py
│   │   ├── billing.py
│   │   ├── admin.py
│   │   └── privacy.py
│   ├── domain/                 # domain services and policies
│   │   ├── accounts/
│   │   ├── catalog/
│   │   ├── learning/
│   │   ├── billing/
│   │   ├── notifications/
│   │   └── privacy/
│   ├── db/                     # session, models, repositories, migrations
│   ├── integrations/           # Stripe, video, storage, email, Redis
│   └── workers/                # async jobs and retry handlers
├── alembic/                    # migration scripts and env configuration
├── tests/                      # unit, API integration, webhook, security tests
├── docs/ARCHITECTURE.md
├── Dockerfile
├── requirements.txt
└── .github/workflows/ci.yml
```

Keep API schemas separate from persistence models. Domain services own business rules; routers handle transport concerns. Integrations are behind interfaces so Stripe/video/email providers can be replaced in tests or later.

## 4. High-level request flows

### Authentication
Registration validates email and password, records terms/privacy consent versions, hashes the password with Argon2id, and sends a verification email. Login creates a secure session or short-lived access token plus rotating refresh token. Reset tokens are single-use, hashed at rest, short-lived, and invalidated after use. Logout revokes the session/refresh token. Admin access requires role checks and should support MFA before production launch.

### Course access
Published course and lesson metadata may be public. Protected lesson bodies, downloads, quiz submission, and progress endpoints call a centralized entitlement policy: the user must be authenticated and have an active/trialing subscription whose effective period includes the request. The API returns a short-lived signed URL or provider token for private video/resource delivery. The application never trusts client-side progress or plan state.

### Billing
The API creates a Stripe Checkout session using server-configured price IDs. Stripe remains the payment authority; the local database stores customer and subscription identifiers plus normalized status. The webhook endpoint verifies the Stripe signature, inserts the provider event using a unique provider-event ID, and applies the event in a database transaction. Repeated events are no-ops. Cancellation updates local effective end dates and entitlement policy. Billing portal links are created server-side.

### Progress and quizzes
Lesson completion uses an upsert keyed by user and lesson. Course completion is calculated from published/active lessons and can be cached, but the source of truth is lesson progress. Quiz questions/options are versioned or snapshotted at attempt time so historical scores do not change when an administrator edits a quiz. Answers are graded server-side and attempts are immutable after submission.

## 5. Database schema

All tables use UUID primary keys unless otherwise noted, `created_at` and `updated_at` in UTC, and foreign keys. Add indexes for all foreign keys and common status/look-up filters. Use transactions around related writes.

### Identity, consent, and audit
- `users`: id, email (unique, normalized), password_hash, display_name, role (`learner`/`admin`), is_active, email_verified_at, deleted_at, last_login_at.
- `sessions`: id, user_id, refresh_token_hash, expires_at, revoked_at, created_ip_hash, user_agent_hash.
- `consents`: id, user_id, consent_type (`terms`, `privacy`, `marketing`, `cookies`), policy_version, granted, captured_at, source, withdrawn_at.
- `privacy_requests`: id, user_id, type (`access`/`erasure`), status, requested_at, completed_at, notes.
- `audit_events`: id, actor_user_id nullable, action, entity_type, entity_id, metadata_redacted, created_at, request_id.

### Catalog and content
- `courses`: id, slug (unique), title, description, objectives, prerequisites, duration_minutes, thumbnail_key, status (`draft`/`published`), published_at, created_by, updated_by, deleted_at.
- `lessons`: id, course_id, title, description, position, content_type (`video`/`text`/`mixed`), text_body, video_asset_id nullable, is_published, deleted_at; unique `(course_id, position)`.
- `resources`: id, lesson_id, object_key, filename, content_type, byte_size, is_public, created_at.
- `video_assets`: id, lesson_id, provider, provider_asset_id, playback_policy, processing_status, duration_seconds.
- `course_instructors`: course_id, display_name, bio (creator-owned MVP can still normalize this boundary).

### Learning
- `enrollments`: id, user_id, course_id, source, active, started_at, last_accessed_at; unique `(user_id, course_id)`.
- `lesson_progress`: id, user_id, lesson_id, completed, completed_at, last_position_seconds, updated_at; unique `(user_id, lesson_id)`.
- `quizzes`: id, lesson_id, title, pass_score, version, published.
- `quiz_questions`: id, quiz_id, prompt, position, points, version.
- `quiz_options`: id, question_id, option_text, position, is_correct (never expose this field to learner responses).
- `quiz_attempts`: id, user_id, quiz_id, quiz_version, score, passed, submitted_at.
- `quiz_answers`: id, attempt_id, question_id, selected_option_id, is_correct, points_awarded.

### Billing and asynchronous work
- `subscription_plans`: id, code (`monthly`/`annual`), provider_price_id (unique), display_name, amount_minor, currency, active.
- `subscriptions`: id, user_id, provider_customer_id, provider_subscription_id (unique), plan_id, status, current_period_start, current_period_end, cancel_at_period_end, canceled_at.
- `payment_events`: id, provider_event_id (unique), event_type, payload_hash, received_at, processed_at, processing_status, error_message.
- `outbox_events`: id, event_type, aggregate_type, aggregate_id, payload, occurred_at, published_at, attempts, next_attempt_at.
- `notification_deliveries`: id, user_id, type, destination, provider_message_id, status, sent_at, failure_reason; unique idempotency key.

Retention and deletion jobs anonymize or remove user data according to the approved retention schedule. Financial/provider records needed for legal obligations are retained with user-identifying fields minimized or anonymized.

## 6. API surface

Prefix APIs with `/api/v1`. Representative endpoints:
- `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/password-reset`, `POST /auth/verify-email`.
- `GET /courses`, `GET /courses/{slug}`, `GET /courses/{id}/lessons`.
- `GET /me/dashboard`, `GET/PUT /me/profile`, `GET/POST /lessons/{id}/progress`.
- `POST /quizzes/{id}/attempts`, `GET /quizzes/{id}/results`.
- `POST /billing/checkout`, `GET /billing/subscription`, `POST /billing/portal`, `POST /webhooks/stripe`.
- `GET/POST/PUT /admin/courses`, `POST/PUT/DELETE /admin/lessons`, quiz/resource management, users and reports.
- `GET /privacy/export`, `POST /privacy/erasure`.

Use consistent error envelopes, pagination, request IDs, and OpenAPI-generated client contracts. Webhook endpoints are isolated from browser CSRF semantics and protected by provider signature verification.

## 7. Security, privacy, and accessibility

Use HTTPS/TLS everywhere, HSTS, secure/HttpOnly/SameSite cookies where cookie sessions are selected, CSRF tokens for state-changing browser requests, strict CORS allowlists, CSP/security headers, parameterized SQL through SQLAlchemy, output encoding, upload type/size validation, and rate limiting on login/reset/payment/webhook endpoints. Apply RBAC dependencies to every admin route; test horizontal and vertical privilege escalation. Redact tokens, passwords, payment payloads, and sensitive personal data from logs.

Use Stripe-hosted checkout and do not store PAN/CVV. Verify webhook signatures and use idempotency keys for outbound payment operations. Store secrets only in the deployment secret manager. Admin accounts should use MFA and separate operational access.

Document processors (Stripe, video, email, hosting), lawful bases, retention, cookie categories, and international transfers in the privacy notice. Record policy versions and consent timestamps. Provide authenticated export and deletion-request workflows, with authorization, audit trail, and a manual/legal hold path.

Design to WCAG 2.1 AA: semantic controls, visible focus, keyboard operation, sufficient contrast, labels, accessible validation/errors, screen-reader-friendly navigation, captions/transcripts when available, and responsive layouts. Test current Chrome, Safari, Firefox, and Edge on desktop/mobile widths.

## 8. Performance, reliability, and observability

Target approximately 2-second normal page/API responses. Index catalog status/slug and progress/subscription lookups, paginate lists, cache public catalog responses briefly, and use CDN/provider delivery for media. Set timeouts and bounded retries for every external service; show actionable fallback errors.

Run API and worker processes separately so email/export work cannot block requests. Use readiness checks for database/Redis and liveness checks for process health. Use encrypted automated PostgreSQL backups, defined RPO/RTO, and quarterly restore drills. Use rolling/blue-green deployments, migration compatibility, and documented rollback.

Emit structured logs with request ID, actor ID where safe, route, status, duration, and provider event ID. Monitor error rate, latency, login failures, webhook backlog/failures, subscription sync drift, worker queue age, database capacity, backup status, and video/provider failures. Alert on actionable thresholds; never log secrets or raw payment data.

## 9. CI/CD and environments

GitHub Actions on pushes and pull requests runs dependency installation with lock discipline, Ruff formatting/linting, mypy where applicable, pytest unit/API/integration tests, migration checks, dependency vulnerability scan, Docker build, and (on protected main) image vulnerability scan. PostgreSQL and Redis service containers support integration tests. Require review and green CI on main.

Use separate development, staging, and production configurations and databases. Build one immutable image per commit, publish to a registry, deploy to staging automatically from main, run smoke tests, then require an approval gate for production. Run Alembic migrations as a controlled release job before application rollout; migrations must be backward-compatible. Keep secrets and provider credentials environment-specific. Production deployments support fast rollback to the prior image, subject to migration compatibility.

The initial required workflow runs pytest on pushes to `main`; it should be expanded to the full quality gates above as the application grows.

## 10. Testing strategy and launch checklist

Unit-test password/token policies, entitlement decisions, progress calculation, quiz grading, consent/deletion rules, and webhook event transitions. Integration-test migrations, repository behavior, authentication, RBAC, catalog visibility, signed media access, checkout initiation, webhook idempotency, and notification outbox retries. Add browser smoke tests for registration, subscription, course resume, quiz submission, cancellation, and admin publishing. Run dependency/container scanning and basic OWASP security tests.

Before launch: complete legal/privacy review; configure Stripe products/webhooks and test cards; verify video signing and captions; configure email DNS; enable backups and restore test; configure monitoring/alerts; seed an MFA-protected admin; test GDPR export/deletion; perform accessibility and responsive checks; load-test expected concurrency; verify HTTPS, cookie, CSP, CORS, and rate-limit settings; document incident response, support, retention, and recovery procedures.

## 11. Explicit trade-offs and future evolution

A modular monolith is cheaper and easier to operate than microservices at MVP scale. Redis and a worker are used only where asynchronous work improves reliability. Stripe, managed video, and object storage reduce compliance and bandwidth risk at the cost of vendor dependency; provider interfaces and normalized local state preserve replacement options. Search starts with PostgreSQL filtering/full-text search; a dedicated search engine is deferred. Advanced analytics, native apps, marketplaces, forums, certificates, SCORM/xAPI, localization, and offline downloads remain out of scope.
