# LMS Architecture Plan

**Status:** Approved  
**Source PRD:** [Minimal Paid PDF Learning Portal — PRD](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS/pages/393410)  
**Project:** LMS  
**Architecture scope:** MVP

## 1. Architecture Summary

LMS is a modular FastAPI monolith for up to 1,000 registered students and 100 concurrent users. It uses server-rendered HTML with Jinja2 and HTMX for a focused, accessible UI, PostgreSQL for transactional data, private S3-compatible object storage for PDF files, Stripe Checkout for one-time payments, and an email provider for account and purchase notifications.

The application is intentionally a monolith for MVP simplicity and operational reliability. Domain boundaries are explicit in the code so services can be extracted later if scale or team structure requires it.

### Technology stack

- **Runtime:** Python 3.12
- **Web/API:** FastAPI, Uvicorn, Starlette
- **UI:** Jinja2 templates, HTMX, progressive enhancement, PDF.js viewer
- **Persistence:** PostgreSQL 16, SQLAlchemy 2, Alembic
- **Validation:** Pydantic v2 and pydantic-settings
- **Authentication:** Argon2id password hashing, server-side session identifiers in secure HttpOnly cookies, Redis session/rate-limit support
- **Payments:** Stripe Checkout and signed webhook verification
- **File storage:** Private S3-compatible bucket using boto3; no public object ACLs or public URLs
- **Email:** Transactional email provider through a small adapter interface
- **Testing:** pytest, pytest-asyncio, HTTPX, factory fixtures
- **Quality:** Ruff, mypy (where applicable), security dependency scanning in CI
- **Deployment:** Multi-stage Docker image behind a TLS-terminating reverse proxy or managed ingress

## 2. Repository and Folder Structure

```text
.
├── app/
│   ├── main.py                 # FastAPI app, middleware, startup, routers
│   ├── core/
│   │   ├── config.py           # Environment configuration
│   │   ├── db.py               # Engine, session factory, transaction helpers
│   │   ├── security.py         # Passwords, sessions, CSRF, authorization
│   │   └── logging.py          # Structured logging and request correlation
│   ├── models/                 # SQLAlchemy models and relationships
│   ├── schemas/                # Pydantic request/response schemas
│   ├── api/routes/
│   │   ├── auth.py
│   │   ├── catalog.py
│   │   ├── checkout.py
│   │   ├── content.py
│   │   ├── progress.py
│   │   ├── admin.py
│   │   └── webhooks.py
│   ├── services/
│   │   ├── payments.py         # Stripe adapter and reconciliation
│   │   ├── storage.py          # Private object storage and streaming
│   │   ├── email.py            # Email provider adapter
│   │   └── enrollment.py
│   ├── templates/               # Accessible Jinja2 pages
│   ├── static/                  # CSS, JS, PDF.js assets
│   └── dependencies.py          # Current user, admin, DB dependencies
├── migrations/                  # Alembic configuration and revisions
├── tests/                       # Unit, integration, authorization, webhook tests
├── docs/ARCHITECTURE.md
├── app/main.py
├── requirements.txt
├── Dockerfile
└── .github/workflows/ci.yml
```

Routes should remain thin: validate input, invoke a domain service, and render/return a response. Business rules belong in services, and authorization must be checked server-side in the service or route dependency rather than relying on UI state.

## 3. Data Model

PostgreSQL is the source of truth for users, catalog, payment state, enrollment, and progress. All tables use UUID primary keys unless a provider-specific external ID is required. Every mutable business table has `created_at` and `updated_at` timestamps stored in UTC.

### `users`

- `id` UUID primary key
- `email` CITEXT unique, required
- `password_hash` required (Argon2id)
- `display_name` required
- `role` enum: `student`, `admin`
- `is_active` boolean default true
- `email_verified_at` nullable timestamp
- `created_at`, `updated_at`

### `password_reset_tokens`

- `id` UUID primary key
- `user_id` foreign key to users, indexed
- `token_hash` unique
- `expires_at`, `used_at` nullable
- `created_at`

Only a hash of a reset token is stored. Tokens are single-use and short-lived.

### `courses`

- `id` UUID primary key
- `slug` unique
- `title`, `description`, `thumbnail_key` nullable
- `price_minor` non-negative integer
- `currency` three-character code
- `status` enum: `draft`, `published`, `unpublished`
- `created_by` foreign key to users
- `created_at`, `updated_at`, `published_at` nullable

Published catalog queries are indexed by status and updated time.

### `lessons`

- `id` UUID primary key
- `course_id` foreign key, indexed
- `title`, `description` nullable
- `storage_key` unique, required
- `sort_order` integer
- `page_count` nullable
- `is_active` boolean
- `created_at`, `updated_at`

Unique `(course_id, sort_order)` prevents ambiguous ordering. Replacements create a new object key and remove the old object only after the database transaction is safe.

### `purchases`

- `id` UUID primary key
- `user_id`, `course_id` foreign keys, indexed
- `stripe_checkout_session_id` unique
- `stripe_payment_intent_id` unique nullable
- `amount_minor`, `currency`
- `status` enum: `pending`, `paid`, `failed`, `refunded`
- `paid_at`, `refunded_at` nullable
- `created_at`, `updated_at`

A unique `(user_id, course_id)` constraint applies to active/paid purchase semantics, with application handling for repurchase after refund if that policy is enabled.

### `enrollments`

- `id` UUID primary key
- `user_id`, `course_id` foreign keys
- `purchase_id` unique foreign key
- `status` enum: `active`, `revoked`
- `enrolled_at`, `revoked_at` nullable

Unique `(user_id, course_id)` ensures one effective enrollment. Enrollment is created only after verified payment completion.

### `lesson_progress`

- `id` UUID primary key
- `enrollment_id`, `lesson_id` foreign keys
- `completed_at` nullable
- `updated_at`

Unique `(enrollment_id, lesson_id)`. Completion percentage is calculated as completed active lessons divided by the course's active lesson count; courses with no lessons show 0%.

### `payment_events`

- `id` UUID primary key
- `provider_event_id` unique
- `event_type`
- `payload_json` encrypted or access-restricted JSONB
- `processed_at`, `failed_at`, `created_at`

Stripe webhook processing is idempotent: insert the provider event under a unique constraint, then process it in a transaction. Replayed events never duplicate purchases or enrollments.

### `email_events` and `audit_logs`

`email_events` records recipient, template, provider message ID, status, and timestamps without storing unnecessary message content. `audit_logs` records actor, action, entity type/ID, request ID, and minimal metadata for admin changes, payment reconciliation, and access-sensitive operations.

## 4. Main Flows

### Registration and login

Registration validates email and password policy, normalizes email, hashes with Argon2id, and sends verification email if enabled. Login creates a random server-side session ID, stores session state in Redis, and sets a Secure, HttpOnly, SameSite=Lax cookie. Logout invalidates the session. Password reset links contain one-time random tokens whose hashes are stored in PostgreSQL.

### Catalog and purchase

Public pages list published courses and show title, description, price, thumbnail, and lesson count. Authenticated users see their purchase state. Checkout creates a pending purchase and a Stripe Checkout Session using server-side price data; client-submitted prices are never trusted. The success page is informational only. Stripe's verified webhook is authoritative for marking a purchase paid and creating the enrollment, after which the student receives confirmation email.

### Protected PDF viewing

Lesson access first authenticates the session, verifies an active enrollment for the course, verifies the lesson belongs to the course and is active, and then creates a short-lived (for example, 60 seconds) authorized content token or server-side streaming response. The object storage bucket remains private. Responses use `Content-Type: application/pdf`, `Content-Disposition: inline`, `Cache-Control: private, no-store`, and support byte ranges where practical for prompt viewing. The UI uses a configured PDF.js viewer without a download control. This is deterrence and access control, not DRM: screenshots, browser developer tools, copying, and determined capture cannot be absolutely prevented.

### Progress

Only an enrolled student can mark one of that enrollment's lessons complete. The operation is idempotent and protected against cross-user or cross-course IDs. Course progress is calculated server-side and displayed from active lesson records.

### Administration

Admin routes require an active user with the `admin` role and a fresh authenticated session. Admins can create/edit/publish/unpublish courses, upload/replace/reorder/remove lessons, set prices, and view purchases/enrollments/progress. Destructive actions require explicit confirmation and are recorded in `audit_logs`. Uploaded files are checked for type, size, and PDF signature; filenames supplied by users are never used as storage keys.

## 5. Security and Privacy

- HTTPS is mandatory in every deployed environment; redirect HTTP to HTTPS.
- Use Secure, HttpOnly, SameSite cookies, session rotation on login, CSRF tokens on browser state-changing requests, and strict CORS (same-origin by default).
- Use Argon2id with calibrated parameters; never log passwords, reset tokens, payment secrets, or PDF URLs.
- Verify Stripe webhook signatures and use idempotent event processing.
- Apply login, reset, checkout, webhook, and content-delivery rate limits using Redis or a compatible managed service.
- Use parameterized SQL through SQLAlchemy and validate all request data through Pydantic.
- Store secrets only in deployment secret management/environment injection.
- Keep PDFs, thumbnails, and generated private assets in non-public buckets with least-privilege IAM.
- Minimize PII to account, support, and payment-record needs; define retention and deletion procedures appropriate to applicable law.
- Provide accessible labels, keyboard navigation, readable contrast, focus states, and semantic HTML for WCAG 2.1 AA basics.
- Record security-relevant admin and payment actions in restricted audit logs.

## 6. Performance, Availability, and Operations

The target is 99.5% monthly uptime, under three seconds for normal main-page loads, and prompt PDF start on broadband. Use indexed catalog and enrollment queries, pagination for admin lists, connection pooling, compressed HTML, and cache public catalog responses carefully. PDFs are delivered by object storage rather than the application database.

Deploy at least two application replicas when the platform permits; the app remains stateless except for PostgreSQL and Redis. Add `/health/live` and `/health/ready` endpoints. Emit structured JSON logs with request IDs and error context, but exclude PII and secrets. Monitor error rate, latency, database saturation, storage failures, payment webhook failures, and email failures.

PostgreSQL uses automated daily backups plus point-in-time recovery where provided. Object storage uses versioning or a retention policy. Restoration must be tested periodically and documented. Database migrations run as a controlled release step before application traffic is shifted; backwards-compatible migrations are preferred.

## 7. CI/CD and Environments

GitHub Actions runs on pushes to `main` and pull requests. CI installs dependencies, runs Ruff, tests, and (when configured) mypy, with PostgreSQL and Redis service containers for integration tests. Dependency and container vulnerability scans should run at least on the default branch and on release builds.

Environments are local, staging, and production. Staging uses separate database, storage bucket, Stripe test keys, and email credentials. Production deployment builds the multi-stage Docker image, scans it, runs migrations, performs health checks, and rolls out without exposing the image's development tooling. Production secrets are never committed. Releases should be tagged and reversible to the prior image, subject to migration compatibility.

## 8. Testing Strategy

- Unit tests for pricing, enrollment rules, progress calculation, authorization helpers, and webhook idempotency.
- API/integration tests for registration, login/logout, password reset, catalog visibility, payment transitions, admin RBAC, and protected lesson access.
- Negative authorization tests proving an unpaid user, another student, and an inactive enrollment cannot read a PDF or mutate progress.
- Storage adapter tests using a local/mock S3-compatible service.
- Browser smoke tests for catalog, checkout handoff, viewer, completion, and admin publish flow before production releases.
- Accessibility checks for primary pages and manual keyboard testing.

## 9. Explicit MVP Trade-offs

The solution deliberately avoids microservices, a SPA build pipeline, subscriptions, social login, DRM, and analytics complexity. Stripe handles card data and payment-sensitive operations. Private storage plus server-side authorization meets the PRD's protected-content requirement while clearly acknowledging that absolute prevention of copying, screenshots, or recording is not technically possible.
