# Functional Specification Document
## FS-01 — Authentication & Real-time Infrastructure

| Field | Details |
|-------|---------|
| Document ID | FS-01 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the Authentication system and the real-time Socket.io infrastructure for EduPulse. It is the foundational spec that all other eight FSD documents depend on — every feature in EduPulse requires a valid authenticated session, and three features (live submission feed, live activity feed, leaderboard) require an active Socket.io connection.

**Intended readers:** Backend engineers (all sections), QA engineers (sections 3, 7, 9), frontend engineers (sections 3.1–3.2, 4).

### 1.2 Product / Feature Scope
EduPulse uses a stateless JWT-based authentication system with two token types: a short-lived access token (15 min) stored in memory on the client, and a long-lived refresh token (7 days) stored in an httpOnly cookie backed by Redis. The real-time layer uses Socket.io rooms to push events to role-specific dashboards without polling.

### 1.3 Intended Audience and Reading Suggestions
- **Backend engineers:** Read all sections in full.
- **Frontend engineers:** Focus on sections 3.1 (login flow), 3.2 (session management), 4.3 (API interfaces), 7.2 (error matrix).
- **QA engineers:** Focus on sections 3, 7, 9.
- **Security reviewers:** Focus on sections 3.1.2, 3.2.2, 5.5, 6.

### 1.4 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|------------|
| JWT | JSON Web Token — a signed, base64-encoded token containing user identity claims |
| Access Token | Short-lived JWT (15 min) sent in `Authorization: Bearer` header on every API request |
| Refresh Token | Long-lived random hex string (7 days) stored in Redis; sent only via httpOnly cookie to `/api/auth` routes |
| httpOnly Cookie | Browser cookie inaccessible to JavaScript; prevents XSS-based token theft |
| Socket.io Room | Named group of socket connections; events emitted to a room are received by all members |
| Redis | In-memory key-value store used for refresh token storage and cache |
| bcrypt | Password hashing algorithm with intentional cost factor to resist brute-force |
| Rate Limiting | Restricting the number of requests from a single IP within a time window |
| CORS | Cross-Origin Resource Sharing — HTTP headers allowing browser requests from a different origin |
| Token Rotation | Issuing a new refresh token on every `/refresh` call and invalidating the old one |
| REQ-0xx | Requirement ID cross-referenced from the EduPulse CRD v1.0 |

### 1.5 References
- EduPulse CRD v1.0 (`docs/01-CRD.md`) — REQ-021, REQ-022
- EduPulse Product Spec v1.0 (`docs/02-ProductSpec.md`) — Sections 3, 8.1
- Source: `src/modules/auth/service.ts`, `src/modules/auth/routes.ts`, `src/modules/auth/middleware.ts`, `src/realtime/socket.ts`
- ISO/IEC/IEEE 29148:2018 — Requirements engineering standard

### 1.6 Document Conventions
- **SHALL** — mandatory requirement; must be implemented for acceptance
- **SHOULD** — recommended; deviation requires documented justification
- **MAY** — optional; implemented at engineering discretion
- Requirement IDs follow scheme `FR-01.N` (functional) and `NFR-01.N` (non-functional)
- Acceptance criteria use Given / When / Then format

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Browser((Browser)) -->|HTTPS POST| AuthAPI[Auth API\n/api/auth/*]
  AuthAPI -->|bcrypt + UUID| MySQL[(MySQL\nusers table)]
  AuthAPI -->|SET / DEL| Redis[(Redis\nrt:{token})]
  Browser -->|Bearer token| ProtectedAPI[Protected Routes\n/api/student,teacher,manager]
  ProtectedAPI -->|jwt.verify| Middleware[authenticate middleware]
  Browser -->|WebSocket| SocketIO[Socket.io Server]
  SocketIO -->|join-room| Rooms[teacher:{classId}\nmanager:{programId}]
  AssessmentEngine[Assessment Engine] -->|emit new-submission| SocketIO
```

### 2.2 Product Functions (High-level)
- User registration with role assignment (student / teacher / manager)
- Credential-based login returning JWT access token + httpOnly refresh token cookie
- Silent access token refresh via refresh token rotation
- Logout with immediate session invalidation (Redis DEL)
- Role-based route protection middleware (`authenticate` + `authorize`)
- Login brute-force protection (rate limiting: 10 attempts / 15 min / IP)
- Socket.io room management: clients join rooms keyed by classId or programId
- Real-time event emission: `new-submission` and `assigned-assessment` to correct rooms

### 2.3 User Classes and Characteristics

| User class | Description | Technical expertise | Key needs |
|------------|-------------|---------------------|-----------|
| Student | School student Gr. 6–8 | Low | Transparent auth, no manual token management |
| Teacher | Class teacher | Low–Medium | Persistent session across school day, live feed updates |
| Manager | Program manager | Medium | Access to all schools' data, live activity feed |
| System (Assessment Engine) | Internal service emitting events post-submit | N/A | Reliable IO singleton for emitting to rooms |

### 2.4 Operating Environment
- **Runtime:** Node.js 20 (TypeScript compiled via `tsc`)
- **Framework:** Express 4.x, Socket.io 4.x
- **Database:** MySQL 8.0 (AWS RDS)
- **Cache / Session Store:** Redis (Upstash, cloud-managed)
- **Browser support:** Chrome, Firefox, Safari — current versions, desktop and tablet
- **Network:** HTTPS in production (Let's Encrypt); HTTP in development (localhost:3000)

### 2.5 Design and Implementation Constraints
- Access tokens shall NOT be stored in `localStorage` or `sessionStorage` (XSS exposure risk)
- Refresh tokens shall be stored in Redis; in-memory or DB storage is not acceptable
- Passwords shall be hashed with bcrypt at cost factor 12; MD5, SHA-256, or plaintext are prohibited
- All auth routes shall return the same error message for invalid email and invalid password to prevent username enumeration
- Socket.io CORS origin shall be locked to `FRONTEND_ORIGIN` in production; wildcard (`*`) is permitted only in development

### 2.6 Assumptions and Dependencies
- MySQL `users` table is pre-seeded with school/class/program FK references by an administrator
- Redis is available and reachable at `REDIS_URL` before the server starts
- JWT secrets (`JWT_SECRET`, `JWT_REFRESH_SECRET`) are set in environment variables; app shall not start without them
- The frontend stores the access token in a module-level JavaScript variable (in-memory), not in browser storage

---

## 3. Functional Requirements

### 3.1 Feature: User Registration

#### 3.1.1 Description and Rationale
Allows creation of new user accounts with a validated role. In production accounts are created by an administrator; the endpoint also supports development seeding. Linked to CRD REQ-021.

#### 3.1.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.1 | The system shall accept `POST /api/auth/register` with `name`, `email`, `password`, and `role` in the request body | Must | REQ-021 |
| FR-01.2 | The system shall validate: name ≥ 2 chars, email format valid, password ≥ 8 chars, role ∈ {student, teacher, manager} | Must | REQ-021 |
| FR-01.3 | The system shall return HTTP 409 if the email is already registered | Must | REQ-021 |
| FR-01.4 | The system shall hash the password with bcrypt at cost factor 12 before storing | Must | REQ-022 |
| FR-01.5 | The system shall generate a UUID v4 as the user's primary key | Must | REQ-021 |
| FR-01.6 | The system shall return HTTP 201 with `{ data: { userId, message } }` on success | Must | REQ-021 |
| FR-01.7 | The system shall accept optional `schoolId`, `classId`, `programId` for FK assignment at registration | Should | REQ-021 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a valid registration body **WHEN** `POST /api/auth/register` is called **THEN** a new user row is inserted in MySQL with a hashed password and HTTP 201 is returned
- **GIVEN** an email that already exists **WHEN** `POST /api/auth/register` is called **THEN** HTTP 409 is returned with error code `CONFLICT`
- **GIVEN** an invalid email format **WHEN** `POST /api/auth/register` is called **THEN** HTTP 400 is returned with Zod validation details
- **GIVEN** a password of 7 characters **WHEN** `POST /api/auth/register` is called **THEN** HTTP 400 is returned

#### 3.1.4 Business Rules
- Email is normalised to lowercase before duplicate check and storage
- Role cannot be changed after account creation via any API endpoint
- UUIDs are used as PKs; auto-increment integers are not permitted (per design constraint)

---

### 3.2 Feature: Login and JWT Issuance

#### 3.2.1 Description and Rationale
Authenticates a user by email and password, issues a short-lived JWT access token and a long-lived httpOnly refresh token. Linked to CRD REQ-022.

#### 3.2.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.8 | The system shall accept `POST /api/auth/login` with `email` and `password` | Must | REQ-022 |
| FR-01.9 | The system shall return the same error message `"Invalid email or password"` whether the email does not exist or the password is wrong | Must | REQ-022 |
| FR-01.10 | The system shall sign a JWT access token with payload `{ userId, role, classId?, schoolId?, programId? }` and 15-minute expiry | Must | REQ-022 |
| FR-01.11 | The system shall generate a 64-character random hex refresh token and store it in Redis with key `rt:{token}` and TTL of 604800 seconds (7 days) | Must | REQ-022 |
| FR-01.12 | The system shall set the refresh token as an httpOnly, SameSite=lax cookie scoped to path `/api/auth` | Must | REQ-022 |
| FR-01.13 | The system shall return the access token in the response body; the refresh token shall NOT appear in the response body | Must | REQ-022 |
| FR-01.14 | The system shall return HTTP 401 if the account `is_active = 0` with message `"Your account has been disabled"` | Must | REQ-022 |
| FR-01.15 | The login endpoint shall be rate-limited to 10 requests per IP per 15-minute window, returning HTTP 429 on excess | Must | REQ-022 |
| FR-01.16 | The system shall update `last_active_at` timestamp for the user on successful login | Should | REQ-022 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** correct credentials **WHEN** `POST /api/auth/login` is called **THEN** HTTP 200 is returned with `accessToken` in body and `refreshToken` cookie set (httpOnly, path=/api/auth)
- **GIVEN** wrong password **WHEN** `POST /api/auth/login` is called **THEN** HTTP 401 is returned; response body does not indicate which field was wrong
- **GIVEN** 11 login attempts from the same IP in 14 minutes **WHEN** the 11th request arrives **THEN** HTTP 429 is returned with `"Too many login attempts"` message
- **GIVEN** `is_active = 0` for the user **WHEN** login is attempted **THEN** HTTP 401 is returned with disabled account message

#### 3.2.4 Business Rules
- The JWT payload is base64-encoded but not encrypted; it shall not contain passwords, PII, or sensitive secrets
- The `secure` cookie flag shall be `true` in production (HTTPS); `false` is acceptable only in `development` environment

---

### 3.3 Feature: Access Token Refresh

#### 3.3.1 Description and Rationale
Allows silent renewal of an expired access token using the refresh token cookie, with rotation on every call. Linked to CRD REQ-022.

#### 3.3.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.17 | The system shall accept `POST /api/auth/refresh` reading the refresh token from the `refreshToken` httpOnly cookie | Must | REQ-022 |
| FR-01.18 | The system shall look up the token in Redis; if not found, return HTTP 401 | Must | REQ-022 |
| FR-01.19 | The system shall re-fetch the user from MySQL on refresh to pick up any role or class assignment changes since last login | Must | REQ-022 |
| FR-01.20 | The system shall delete the old refresh token from Redis and generate and store a new one (token rotation) | Must | REQ-022 |
| FR-01.21 | The system shall set the new refresh token as an httpOnly cookie replacing the old one | Must | REQ-022 |
| FR-01.22 | The system shall return a new access token in the response body | Must | REQ-022 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** a valid refresh token cookie **WHEN** `POST /api/auth/refresh` is called **THEN** a new access token is returned and the old refresh token is deleted from Redis
- **GIVEN** an expired or non-existent refresh token **WHEN** `POST /api/auth/refresh` is called **THEN** HTTP 401 is returned
- **GIVEN** a refresh token that has already been used once **WHEN** used again **THEN** HTTP 401 is returned (token is gone from Redis after rotation)

---

### 3.4 Feature: Logout

#### 3.4.1 Description and Rationale
Immediately invalidates the session by deleting the refresh token from Redis and clearing the cookie.

#### 3.4.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.23 | The system shall accept `POST /api/auth/logout` and delete the refresh token from Redis | Must | REQ-022 |
| FR-01.24 | The system shall clear the `refreshToken` cookie from the browser | Must | REQ-022 |
| FR-01.25 | The system shall return HTTP 200 with `{ data: { message: "Logged out successfully." } }` | Must | REQ-022 |
| FR-01.26 | The system shall NOT revoke the access token on logout; it remains valid until its natural 15-minute expiry | Must | REQ-022 |

#### 3.4.3 Acceptance Criteria
- **GIVEN** a logged-in user **WHEN** `POST /api/auth/logout` is called **THEN** the refresh token key is deleted from Redis and the cookie is cleared
- **GIVEN** logout was called **WHEN** `POST /api/auth/refresh` is attempted with the old cookie **THEN** HTTP 401 is returned

---

### 3.5 Feature: Route Protection Middleware

#### 3.5.1 Description and Rationale
Every protected route in EduPulse uses `authenticate` followed by `authorize(role)` middleware to verify identity and enforce role-based access control. Linked to CRD REQ-021.

#### 3.5.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.27 | The `authenticate` middleware shall read the Bearer token from the `Authorization` header, verify its signature and expiry, and attach the decoded payload to `req.user` | Must | REQ-021 |
| FR-01.28 | If the token is missing, malformed, or expired, `authenticate` shall return HTTP 401 | Must | REQ-021 |
| FR-01.29 | The `authorize(...roles)` middleware shall check `req.user.role` against the allowed roles array; if not allowed, return HTTP 403 | Must | REQ-021 |
| FR-01.30 | Data-level access control shall be enforced at the SQL query level (scoping by `class_id` or `program_id`) in addition to role middleware | Must | REQ-021 |

#### 3.5.3 Acceptance Criteria
- **GIVEN** a request with no Authorization header **WHEN** hitting any protected route **THEN** HTTP 401 is returned
- **GIVEN** a valid student token **WHEN** hitting `GET /api/teacher/dashboard` **THEN** HTTP 403 is returned
- **GIVEN** a valid teacher token **WHEN** hitting `GET /api/student/dashboard` **THEN** HTTP 403 is returned

---

### 3.6 Feature: Real-time Socket.io Infrastructure

#### 3.6.1 Description and Rationale
Provides a persistent WebSocket layer for pushing events to teacher dashboards, manager dashboards, and student leaderboards without polling. Linked to CRD REQ-010, REQ-017, REQ-024.

#### 3.6.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-01.31 | The system shall initialise a Socket.io server attached to the same HTTP server as Express | Must | REQ-010 |
| FR-01.32 | The system shall handle a `join-room` event from clients, calling `socket.join(room)` and acknowledging with `room-joined` | Must | REQ-010 |
| FR-01.33 | The assessment engine shall emit a `new-submission` event to `teacher:{classId}` after every successful assessment submission | Must | REQ-010 |
| FR-01.34 | The assessment engine shall emit `new-submission` to `manager:{programId}` for every program the submitting student's school belongs to | Must | REQ-017 |
| FR-01.35 | The teacher assign-assessment service shall emit `assigned-assessment` to `student:{studentId}` for each targeted student | Should | REQ-024 |
| FR-01.36 | The Socket.io singleton (`getIO()`) shall be accessible from any module after initialisation; calling it before `initSocket()` shall throw a clear error | Must | REQ-010 |
| FR-01.37 | Socket.io CORS shall be set to `FRONTEND_ORIGIN` in production and `*` in development | Must | REQ-010 |
| FR-01.38 | If Socket.io emit fails (e.g. no connected clients), the error shall be caught silently; it shall NOT cause the assessment submission to fail | Must | REQ-010 |

#### 3.6.3 Acceptance Criteria
- **GIVEN** a teacher's browser is connected and has joined `teacher:{classId}` **WHEN** a student in that class submits an assessment **THEN** the teacher's browser receives `new-submission` within 2 seconds
- **GIVEN** a manager's browser has joined `manager:{programId}` **WHEN** any student in any school in that program submits **THEN** the manager's browser receives `new-submission` within 2 seconds
- **GIVEN** no teacher is connected to a class room **WHEN** a student submits **THEN** the submission is saved successfully to the database (Socket.io failure does not affect submission)

### 3.x Use Cases

**UC-AUTH-01: Student logs in and is redirected to their dashboard**
- **Actors:** Student
- **Preconditions:** Student account exists in MySQL with `is_active = 1`
- **Main flow:**
  1. Student sends `POST /api/auth/login` with email and password
  2. System validates credentials, signs JWT, stores refresh token in Redis
  3. System returns access token + sets cookie
  4. Frontend decodes role from JWT payload, redirects to `/student/dashboard`
- **Exceptions:** Wrong credentials → HTTP 401 same message for both cases

**UC-AUTH-02: Silent token refresh mid-session**
- **Actors:** Any authenticated user (frontend auto-trigger)
- **Preconditions:** Access token is expired; valid refresh token cookie exists
- **Main flow:**
  1. Frontend intercepts a 401 from any API call
  2. Frontend calls `POST /api/auth/refresh`
  3. System validates cookie token in Redis, issues new access token, rotates refresh token
  4. Frontend retries the original request with new access token
- **Exceptions:** Refresh token also expired → frontend redirects to login page

```mermaid
sequenceDiagram
  actor U as User Browser
  participant A as Auth API
  participant DB as MySQL
  participant R as Redis

  U->>A: POST /api/auth/login {email, password}
  A->>DB: SELECT user WHERE email = ?
  DB-->>A: user row
  A->>A: bcrypt.compare(password, hash)
  A->>R: SET rt:{token} userId EX 604800
  A-->>U: 200 { accessToken } + Set-Cookie: refreshToken

  Note over U,R: 15 min later — access token expires

  U->>A: POST /api/auth/refresh (cookie auto-sent)
  A->>R: GET rt:{cookie_token}
  R-->>A: userId
  A->>DB: SELECT user WHERE id = userId
  A->>R: DEL rt:{old_token}
  A->>R: SET rt:{new_token} userId EX 604800
  A-->>U: 200 { accessToken } + Set-Cookie: new refreshToken
```

---

## 4. External Interface Requirements

### 4.1 User Interfaces
Auth is API-only; no server-rendered UI. The frontend (`frontend/index.html`) provides the login form. Role-based redirect is handled client-side after receiving the JWT role claim.

```mermaid
flowchart TD
  A[/login page/] -->|POST credentials| B{Auth API}
  B -->|role=student| C[/student/dashboard/]
  B -->|role=teacher| D[/teacher/dashboard/]
  B -->|role=manager| E[/manager/dashboard/]
  B -->|401| A
```

### 4.2 Hardware Interfaces
None specific to this feature.

### 4.3 Software Interfaces

| Interface | Direction | Protocol / format | Source / destination | Notes |
|-----------|-----------|-------------------|----------------------|-------|
| `POST /api/auth/register` | In | HTTPS / JSON | Browser → Express | Creates user |
| `POST /api/auth/login` | In | HTTPS / JSON | Browser → Express | Returns JWT |
| `POST /api/auth/refresh` | In | HTTPS / Cookie | Browser → Express | Silent refresh |
| `POST /api/auth/logout` | In | HTTPS / Cookie | Browser → Express | Session end |
| MySQL `users` table | Out | TCP / mysql2 | Express → RDS | Credential validation |
| Redis `rt:{token}` keys | Out | TCP / ioredis | Express → Upstash | Refresh token store |
| Socket.io WebSocket | Bidirectional | WSS / JSON events | Browser ↔ Node.js | Real-time channel |

### 4.4 Communications Interfaces
- All production traffic over HTTPS/WSS (TLS 1.2+, Let's Encrypt certificate)
- Cookie security flags in production: `httpOnly=true`, `secure=true`, `sameSite=lax`
- Socket.io transport: WebSocket with long-polling fallback

---

## 5. Data Requirements

### 5.1 Logical Data Model

```
users
  id            CHAR(36) PK
  name          VARCHAR(150)
  email         VARCHAR(255) UNIQUE
  password_hash VARCHAR(255)
  role          ENUM('student','teacher','manager')
  school_id     CHAR(36) FK → schools.id
  class_id      CHAR(36) FK → classes.id
  program_id    CHAR(36) FK → programs.id
  is_active     BOOLEAN DEFAULT TRUE
  last_active_at DATETIME
  created_at    DATETIME

Redis keys
  rt:{refreshToken}  →  userId  (TTL: 604800s)
```

### 5.2 Data Dictionary

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | CHAR(36) | PK, NOT NULL | UUID v4 |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | Lowercase-normalised on write |
| `password_hash` | VARCHAR(255) | NOT NULL | bcrypt hash, cost=12 |
| `role` | ENUM | NOT NULL | student / teacher / manager |
| `is_active` | BOOLEAN | DEFAULT TRUE | Disabling prevents login |
| `last_active_at` | DATETIME | NULL | Updated on login |
| Redis `rt:{token}` | STRING | TTL 7 days | Value = userId |

### 5.3 Data Lifecycle
- User accounts are created by administrators; no self-deletion endpoint
- Refresh tokens auto-expire in Redis after 7 days; deleted immediately on logout
- Access tokens are stateless; no server-side lifecycle tracking

### 5.4 Data Migration / Import-Export
- Initial users seeded via `schema.sql` for development/testing
- Production user provisioning is an admin operation (out of scope for this FSD)

### 5.5 Privacy and Data Classification
- `password_hash` is HIGH sensitivity; never returned in any API response
- `email` is PII; never logged in plain text
- JWT payload (userId, role, classId) is LOW sensitivity; not encrypted but not logged
- Refresh tokens are HIGH sensitivity; stored only in Redis, never in DB or logs

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-01.1 | Performance | Login endpoint response time (p95) | < 500 ms (bcrypt is intentionally slow at ~250 ms) |
| NFR-01.2 | Performance | Token refresh response time (p95) | < 100 ms (Redis lookup + JWT sign) |
| NFR-01.3 | Scalability | Concurrent authenticated sessions | 500 minimum |
| NFR-01.4 | Security | Password storage | bcrypt cost factor 12 minimum |
| NFR-01.5 | Security | Login brute-force protection | 10 attempts / 15 min / IP |
| NFR-01.6 | Security | Token transport | Access token in memory only; refresh token in httpOnly cookie |
| NFR-01.7 | Availability | Auth service availability | 99.5% during school hours (07:00–18:00) |
| NFR-01.8 | Reliability | Redis unavailability impact | Auth and refresh fail gracefully with HTTP 503; existing valid access tokens continue to work for up to 15 min |
| NFR-01.9 | Realtime latency | Socket.io event delivery (new-submission) | < 2 seconds from submission to teacher/manager browser |
| NFR-01.10 | Security | CORS | `FRONTEND_ORIGIN` only in production |

---

## 7. System Behavior & Error Handling

### 7.1 State Model — User Session

```mermaid
stateDiagram-v2
  [*] --> LoggedOut
  LoggedOut --> LoggedIn : POST /auth/login (valid credentials)
  LoggedIn --> TokenExpired : access token TTL = 15 min
  TokenExpired --> LoggedIn : POST /auth/refresh (valid refresh token)
  TokenExpired --> LoggedOut : POST /auth/refresh (invalid/expired refresh token)
  LoggedIn --> LoggedOut : POST /auth/logout
```

### 7.2 Error Handling Matrix

| Condition | Trigger | System response | User-facing message |
|-----------|---------|-----------------|---------------------|
| Invalid email format | `POST /register` or `POST /login` | HTTP 400 | Zod validation details |
| Duplicate email | `POST /register` | HTTP 409 | `"An account with this email already exists."` |
| Wrong credentials | `POST /login` | HTTP 401 | `"Invalid email or password."` |
| Account disabled | `POST /login` | HTTP 401 | `"Your account has been disabled. Contact your administrator."` |
| Rate limit exceeded | `POST /login` (11th attempt) | HTTP 429 | `"Too many login attempts. Please try again in 15 minutes."` |
| Missing Authorization header | Any protected route | HTTP 401 | `"No token provided."` |
| Expired access token | Any protected route | HTTP 401 | `"Token expired."` |
| Wrong role | Role-protected route | HTTP 403 | `"You do not have permission to access this resource."` |
| Refresh token not in Redis | `POST /refresh` | HTTP 401 | `"Refresh token expired or already used. Please log in again."` |
| Redis unavailable | `POST /login` or `/refresh` | HTTP 503 | `"Service temporarily unavailable."` |
| Socket.io emit failure | Post-submission | Silent catch | No user-facing message; submission succeeds |

### 7.3 Edge Cases and Boundary Conditions
- User changes role between login and refresh → `refreshAccessToken` re-fetches from MySQL; new role reflected in next access token
- User account disabled after login → active access tokens remain valid up to 15 min; `/refresh` fails immediately (MySQL check on refresh)
- Clock skew between server and client → JWT `exp` is evaluated server-side; client clock is irrelevant
- Two simultaneous refresh calls with the same token → first call succeeds and rotates; second call finds the old token gone in Redis → HTTP 401 (acceptable race condition; user re-logs in)

### 7.4 Fallback / Degraded-mode Behavior
- **Redis down:** Login and refresh fail with HTTP 503. Existing valid access tokens continue to function for up to 15 minutes (stateless JWT). Real-time features (Socket.io, leaderboard) are also affected — see FS-02 for leaderboard degradation.
- **MySQL down:** Login and registration fail. Authenticated requests with valid tokens continue to work for routes that use Redis cache (e.g. dashboard, heatmap).

---

## 8. Constraints, Assumptions & Risks

### 8.1 Constraints
- bcrypt at cost 12 takes ~250 ms per hash; login cannot be faster than this
- JWT access tokens cannot be revoked before expiry (stateless); 15-minute window is the accepted trade-off
- AWS Free Tier Redis (Upstash) has a 10,000 command/day limit; each login = 1 SET + 1 UPDATE = 2 commands; each refresh = 1 GET + 1 DEL + 1 SET = 3 commands

### 8.2 Assumptions
- All users are created by an administrator; self-service registration is only used in development
- `FRONTEND_ORIGIN` is correctly set in the production environment file before deployment
- The Socket.io client library is loaded in all three frontend dashboards

### 8.3 Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| JWT secret leaked via version control | Critical — all tokens forgeable | Low | Secrets in `.env`; `.env` in `.gitignore`; rotate immediately if leaked |
| Redis breach exposing refresh tokens | High — sessions hijackable | Low | Refresh tokens are random hex, not JWTs; value = userId only |
| Rate limiter IP spoofing via X-Forwarded-For | Medium — brute-force possible | Medium | Set `trust proxy` in Express when behind Nginx |
| Socket.io reconnect storm on server restart | Medium — performance spike | Medium | PM2 graceful restart; Socket.io handles reconnection with exponential backoff |

### 8.4 Open Issues

| # | Question | Owner | Target |
|---|----------|-------|--------|
| 1 | Should a token denylist (short-lived Redis set) be added for access token revocation on logout? | Engineering | v1.1 |
| 2 | Should Socket.io rooms validate the room name against the user's JWT claims before joining? | Security review | Before production |

---

## 9. Verification & Traceability

### 9.1 Verification Methods

| Requirement ID | Verification method | Acceptance criteria reference |
|----------------|---------------------|-------------------------------|
| FR-01.1 – FR-01.7 | Integration test (Supertest) | 3.1.3 |
| FR-01.8 – FR-01.16 | Integration test (Supertest) + Security test | 3.2.3 |
| FR-01.17 – FR-01.22 | Integration test (Supertest) | 3.3.3 |
| FR-01.23 – FR-01.26 | Integration test (Supertest) | 3.4.3 |
| FR-01.27 – FR-01.30 | Integration test (Supertest) | 3.5.3 |
| FR-01.31 – FR-01.38 | Manual test (two browser tabs) | 3.6.3 |
| NFR-01.4 | Inspection of bcrypt cost factor in `service.ts` | Section 6 |
| NFR-01.5 | Load test: 11 rapid POSTs to `/login` from same IP | Section 6 |

### 9.2 Requirements Traceability Matrix

| FSD ID | Source CRD | Design ref | Test file | Status |
|--------|-----------|------------|-----------|--------|
| FR-01.1–7 | REQ-021 | `auth/service.ts:registerUser` | `tests/integration/auth.test.ts` | Built |
| FR-01.8–16 | REQ-022 | `auth/service.ts:loginUser` | `tests/integration/auth.test.ts` | Built |
| FR-01.17–22 | REQ-022 | `auth/service.ts:refreshAccessToken` | — | Built |
| FR-01.23–26 | REQ-022 | `auth/service.ts:logoutUser` | — | Built |
| FR-01.27–30 | REQ-021 | `auth/middleware.ts` | — | Built |
| FR-01.31–38 | REQ-010, REQ-017, REQ-024 | `realtime/socket.ts` | Manual | Built |

---

## 10. Release & Phasing

### 10.1 MVP vs. Later Phases
- **MVP (built):** All FR-01.1 through FR-01.38 — complete auth system + Socket.io infrastructure
- **v1.1:** Token denylist for immediate access token revocation; Socket.io room authentication via JWT claim validation

### 10.2 Rollout / Migration Plan
- Auth is the first module deployed; all other modules depend on it
- No feature flags required — auth is all-or-nothing
- If JWT secret is rotated in production, all existing sessions are immediately invalidated (expected behaviour)

### 10.3 Dependencies and Sequencing
- Must be deployed before any other API module
- Redis must be available before server start (`connectDB()` validates on startup)
- Socket.io `initSocket()` must be called in `server.ts` before any route emits events

---

## 11. Approval & Sign-Off

| Name | Role | Decision | Date | Comments |
|------|------|----------|------|----------|
| Vignesh P | Author / Owner | Pending | — | |
| Manager (TBD) | Stakeholder | Pending | — | |

**Revision history:**

| Date | Version | Author | Change summary |
|------|---------|--------|----------------|
| 2026-06-02 | v1.0 | Vignesh P | Initial draft |

---

## 12. Appendices

### 12.1 Glossary
See Section 1.4.

### 12.2 Supporting Diagrams
See Section 3.x sequence diagram and Section 7.1 state diagram.

### 12.3 Related Documents
- FS-02 (Student Assessment) — depends on `authenticate` + `authorize('student')`
- FS-03 (Student Progress & Social) — depends on Socket.io leaderboard room
- FS-04 (Teacher Monitoring) — depends on `teacher:{classId}` Socket.io room
- FS-05 (Teacher Actions) — depends on `assigned-assessment` Socket.io event
- FS-06 (Manager Analytics) — depends on `manager:{programId}` Socket.io room
