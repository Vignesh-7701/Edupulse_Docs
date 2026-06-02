# Functional Specification Document
## FS-02 — Student Assessment Flow

| Field | Details |
|-------|---------|
| Document ID | FS-02 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth & Realtime), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the complete student assessment lifecycle: starting a session, presenting adaptive questions, enforcing the 20-minute timer, submitting answers, scoring, and returning results. It covers the server-side assessment engine (`engine.ts`, `scorer.ts`) and the associated frontend screens (assessment screen, results screen).

### 1.2 Product / Feature Scope
A student selects a subject, receives 10 adaptively chosen questions (2 per topic), answers them one at a time within 20 minutes, and receives an immediate scored result with topic-level breakdown on submission. The system emits a `new-submission` event to teacher and manager rooms post-submit.

### 1.3 Intended Audience and Reading Suggestions
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3.1–3.3, 4.1, 7.1–7.2.
- **QA engineers:** Sections 3, 7, 9.

### 1.4 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|------------|
| Assessment Session | One instance of a student taking a subject assessment; stored in the `assessments` table |
| Assessment Question (AQ) | A row in `assessment_questions` linking an assessment session to a question; carries `selected_option` and `is_correct` after submit |
| Adaptive Selection | Choosing question difficulty based on the student's past topic-level performance |
| Topic Breakdown | Per-topic score (0–2) returned after submission |
| `timeLimitSeconds` | 1200 seconds (20 minutes) — enforced client-side for UX; server records `time_taken_secs` but does not reject late submits |
| Idempotency | Property ensuring a duplicate submit request produces no additional DB records |

### 1.5 References
- EduPulse CRD v1.0 — REQ-001, REQ-002, REQ-003, REQ-004, REQ-023
- EduPulse Product Spec v1.0 — Sections 4.2, 4.3, 8.2
- Source: `src/modules/assessment/engine.ts`, `src/modules/assessment/scorer.ts`, `src/modules/assessment/routes.ts`

### 1.6 Document Conventions
- **SHALL** — mandatory; **SHOULD** — recommended; **MAY** — optional
- Requirement IDs: `FR-02.N` (functional), `NFR-02.N` (non-functional)
- Acceptance criteria: Given / When / Then

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Student((Student Browser)) -->|GET /assessments/start/:subject| Engine[Assessment Engine]
  Engine -->|SELECT subject, topics| MySQL[(MySQL)]
  Engine -->|SELECT past scores| MySQL
  Engine -->|SELECT questions ORDER BY RAND| MySQL
  Engine -->|INSERT assessments + assessment_questions| MySQL
  Engine -->|Return 10 questions| Student
  Student -->|POST /assessments/submit| Engine
  Engine -->|Score answers| Scorer[scorer.ts\npure functions]
  Engine -->|INSERT results + topic_results| MySQL
  Engine -->|ZADD leaderboard| Redis[(Redis)]
  Engine -->|DEL dashboard + heatmap cache| Redis
  Engine -->|emit new-submission| SocketIO[Socket.io]
  Engine -->|Return scored result| Student
```

### 2.2 Product Functions (High-level)
- Start an assessment session for a chosen subject (adaptive question selection)
- Enforce one assessment per subject per day per student
- Return 10 questions without correct answers to the client
- Accept student answers with optional time taken
- Score answers server-side using pure functions
- Persist result and topic breakdown in MySQL
- Update Redis leaderboard and invalidate caches
- Emit real-time `new-submission` event
- Return full scored result including correct answers and topic breakdown

### 2.3 User Classes and Characteristics

| User class | Description | Technical expertise | Key needs |
|------------|-------------|---------------------|-----------|
| Student | Takes assessments | Low | Simple MCQ interface, immediate results |
| Assessment Engine | Internal service | N/A | Correct adaptive selection, idempotent submit |

### 2.4 Operating Environment
- Node.js 20 / Express 4.x backend
- MySQL 8.0 — stores questions (10 per topic × 3 difficulties = 30 per topic), assessments, results
- Redis — leaderboard sorted set, dashboard cache
- Frontend: vanilla HTML/CSS/JS (Segment 25); no SPA framework

### 2.5 Design and Implementation Constraints
- Correct answers (`correct_option`) shall NEVER be sent to the client in the start response
- The scoring algorithm is a pure TypeScript function in `scorer.ts` with no DB calls; it shall not be moved to a route handler
- Double-submit prevention shall use the MySQL `is_complete` flag checked before scoring, not a unique constraint alone
- The assessment timer is client-side (display + auto-submit); the server records actual time but does not reject submissions after 1200 seconds

### 2.6 Assumptions and Dependencies
- The question bank is pre-seeded with at least 3 questions per difficulty per topic (9 questions minimum per topic; bank has 10)
- `FS-01` is deployed and `authenticate` + `authorize('student')` middleware is functional
- `classId` is available in `req.user` for Redis leaderboard updates; a student without a class gets `rank: null`

---

## 3. Functional Requirements

### 3.1 Feature: Start Assessment Session

#### 3.1.1 Description and Rationale
Creates a new assessment session, selects 10 adaptive questions, saves them to the DB, and returns the questions to the student. Correct answers are excluded from the response. Linked to CRD REQ-001, REQ-002, REQ-003.

#### 3.1.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-02.1 | The system shall accept `GET /api/assessments/start/:subject` where `:subject` ∈ {mathematics, english, science} | Must | REQ-001 |
| FR-02.2 | The system shall return HTTP 404 if the subject slug is not found in the `subjects` table | Must | REQ-001 |
| FR-02.3 | The system shall return HTTP 409 if the student already has any assessment (complete or in-progress) for that subject on the current calendar day | Must | REQ-002 |
| FR-02.4 | The system shall query the student's average topic score across all past attempts to determine question difficulty per topic | Must | REQ-003 |
| FR-02.5 | The difficulty selection rule shall be: avg% < 30 → easy; 30–70 → medium; > 70 → hard; no history → medium | Must | REQ-003 |
| FR-02.6 | The system shall select 2 random questions per topic at the determined difficulty level using `ORDER BY RAND() LIMIT 2` | Must | REQ-002 |
| FR-02.7 | If fewer than 2 questions exist at the target difficulty for a topic, the system shall fall back to any difficulty for that topic | Must | REQ-002 |
| FR-02.8 | The system shall shuffle the 10 selected questions using Fisher-Yates before returning them | Should | REQ-002 |
| FR-02.9 | The system shall save the assessment and 10 `assessment_questions` rows in a single MySQL transaction; if any insert fails, all shall be rolled back | Must | REQ-002 |
| FR-02.10 | The system shall return `{ assessmentId, subject, totalQuestions: 10, timeLimitSeconds: 1200, questions: [...] }` | Must | REQ-001 |
| FR-02.11 | The response `questions` array shall contain `assessmentQuestionId`, `order`, `topicName`, `questionText`, `optionA–D`; `correctOption` shall NOT be included | Must | REQ-003 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a student with no history for Mathematics **WHEN** `GET /api/assessments/start/mathematics` is called **THEN** 10 questions are returned, all at medium difficulty, `timeLimitSeconds: 1200`, no `correctOption` field in any question
- **GIVEN** a student who scored 80% on Fractions last time **WHEN** starting a Mathematics assessment **THEN** the 2 Fractions questions are drawn from the hard difficulty pool
- **GIVEN** a student who already has a Mathematics assessment today **WHEN** starting another **THEN** HTTP 409 is returned
- **GIVEN** an invalid subject slug `"physics"` **WHEN** starting an assessment **THEN** HTTP 404 is returned

#### 3.1.4 Business Rules
- One assessment per student per subject per calendar day (00:00–23:59 server time)
- Question bank must have ≥ 2 questions per difficulty per topic for correct adaptive behaviour
- `assessmentId` is UUID v4; used as reference on submission

---

### 3.2 Feature: Submit Assessment

#### 3.2.1 Description and Rationale
Receives the student's 10 answers, scores them server-side, persists results, and returns a full scored breakdown. Linked to CRD REQ-004, REQ-023.

#### 3.2.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-02.12 | The system shall accept `POST /api/assessments/submit` with `assessmentId` (UUID), optional `timeTakenSecs` (0–1200), and `answers` array (1–10 items) | Must | REQ-004 |
| FR-02.13 | The system shall return HTTP 404 if `assessmentId` does not exist | Must | REQ-004 |
| FR-02.14 | The system shall return HTTP 403 if the assessment's `student_id` does not match the authenticated user | Must | REQ-004 |
| FR-02.15 | The system shall return HTTP 409 if `is_complete = TRUE` for the assessment (duplicate submit) | Must | REQ-023 |
| FR-02.16 | The system shall score each answer by comparing `selectedOption` to `correct_option` from the `questions` table server-side | Must | REQ-004 |
| FR-02.17 | A null `selectedOption` (unanswered question) shall be scored as incorrect | Must | REQ-023 |
| FR-02.18 | The system shall calculate `totalScore` (0–10) and a topic breakdown (5 rows, score 0–2 each) using pure functions in `scorer.ts` | Must | REQ-004 |
| FR-02.19 | The system shall persist `results`, 5 `topic_results`, and update 10 `assessment_questions` rows in a single MySQL transaction | Must | REQ-004 |
| FR-02.20 | The system shall mark the assessment `is_complete = TRUE` and record `submitted_at` and `time_taken_secs` | Must | REQ-004 |
| FR-02.21 | The system shall recalculate the student's overall average score and call `ZADD` on the Redis leaderboard sorted set | Must | REQ-004 |
| FR-02.22 | The system shall invalidate the student's dashboard cache (`DEL dashboard:{studentId}`) and the class heatmap cache (`DEL heatmap:{classId}`) | Must | REQ-004 |
| FR-02.23 | The system shall emit `new-submission` to `teacher:{classId}` and `manager:{programId}` via Socket.io after successful DB persist | Must | REQ-004 |
| FR-02.24 | The system shall return `{ totalScore, totalQuestions, topicBreakdown, answers (with correctOption exposed), rank, timeTakenSecs }` | Must | REQ-004 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** a student submits 10 answers all correct **WHEN** `POST /api/assessments/submit` is called **THEN** `totalScore: 10` and all topic scores are `2`
- **GIVEN** a student submits with 3 null (unanswered) answers **WHEN** submission is processed **THEN** those 3 are scored as incorrect and topic breakdown reflects 0 for those questions
- **GIVEN** the same `assessmentId` is submitted twice **WHEN** the second request arrives **THEN** HTTP 409 is returned and no duplicate DB rows are created
- **GIVEN** a valid submission **WHEN** a teacher's browser is connected to the class room **THEN** `new-submission` event arrives at the teacher within 2 seconds
- **GIVEN** a student with no `classId` **WHEN** they submit **THEN** submission succeeds with `rank: null`; no Redis leaderboard call is made

#### 3.2.4 Business Rules
- `correct_option` is fetched from MySQL server-side at submit time; it is never cached or sent to the client at start time
- Topic breakdown always contains exactly 5 rows (one per topic in the subject), even if a topic has all null answers
- `rank` in the response is the student's updated leaderboard rank (1 = top of class); null if student has no `classId`

---

### 3.3 Feature: Results Screen

#### 3.3.1 Description and Rationale
The frontend renders the scored result immediately after submit. No separate API endpoint — data is returned by `POST /api/assessments/submit`. Linked to CRD REQ-004.

#### 3.3.2 Functional Requirements

| ID | Requirement (shall statement) | Priority | Source |
|----|-------------------------------|----------|--------|
| FR-02.25 | The results screen shall display total score prominently (e.g. "7 out of 10") | Must | REQ-004 |
| FR-02.26 | The results screen shall display a score label: 8–10 → Strong; 5–7 → Good effort; 3–4 → Needs Work; 0–2 → Weak — prioritise this topic | Must | REQ-004 |
| FR-02.27 | The results screen shall display a topic-wise breakdown table with topic name, score (e.g. "2/2"), and mastery label | Must | REQ-004 |
| FR-02.28 | The results screen shall list all 10 questions with the student's answer, correct answer, and a correct/incorrect indicator | Should | REQ-004 |
| FR-02.29 | The results screen shall provide a "Go to Dashboard" button | Must | REQ-004 |
| FR-02.30 | The results screen shall NOT provide a "Retry" button unless a teacher-assigned assessment is pending for that subject | Must | REQ-002 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** a submit response with `totalScore: 6` **WHEN** the results screen renders **THEN** label "Good effort" is shown
- **GIVEN** a topic with `score: 0` **WHEN** results screen renders **THEN** that row shows "0/2" and "Weak" label
- **GIVEN** no pending teacher assignment for the subject **WHEN** results screen renders **THEN** no retry/start-again button is shown

---

### 3.x Use Cases

**UC-ASSESS-01: Student completes a Mathematics assessment**
- **Actors:** Student
- **Preconditions:** Student logged in; no Mathematics assessment taken today
- **Main flow:**
  1. Student clicks "Start Assessment" on Math subject card
  2. Frontend calls `GET /api/assessments/start/mathematics`
  3. System runs adaptive selection, saves session, returns 10 questions
  4. Frontend displays Question 1 of 10 with timer at 20:00
  5. Student answers questions one at a time; clicks Next
  6. On Question 10 student clicks Submit
  7. Frontend calls `POST /api/assessments/submit`
  8. System scores, persists, emits Socket.io event
  9. Frontend renders results screen
- **Alternate flow A:** Timer reaches 0:00 → frontend auto-calls submit with whatever answers are selected; unanswered questions have `selectedOption: null`
- **Exceptions:** Server returns 500 → frontend shows "Something went wrong. Please try again."

```mermaid
sequenceDiagram
  actor S as Student Browser
  participant A as Assessment API
  participant DB as MySQL
  participant R as Redis
  participant IO as Socket.io

  S->>A: GET /api/assessments/start/mathematics
  A->>DB: Check same-day attempt
  A->>DB: Get past topic scores
  A->>DB: SELECT 2 questions per topic (adaptive)
  A->>DB: INSERT assessments + assessment_questions (transaction)
  A-->>S: { assessmentId, timeLimitSeconds:1200, questions:[...] }

  Note over S: Student answers 10 questions in ≤20 min

  S->>A: POST /api/assessments/submit { assessmentId, answers }
  A->>DB: Fetch questions with correct_option
  A->>A: scoreAnswers() — pure function
  A->>DB: UPDATE assessments is_complete=TRUE (transaction)
  A->>DB: INSERT results + topic_results
  A->>R: ZADD leaderboard, DEL dashboard + heatmap
  A->>IO: emit new-submission to teacher:classId + manager:programId
  A-->>S: { totalScore, topicBreakdown, answers, rank }
```

### 3.y Feature Interaction / Dependency Map
- Start assessment → depends on `authenticate` + `authorize('student')` (FS-01)
- Submit → triggers leaderboard update consumed by FS-03 (Leaderboard)
- Submit → triggers `new-submission` event consumed by FS-04 (Teacher Live Feed)
- Submit → triggers `new-submission` event consumed by FS-06 (Manager Live Feed)
- Submit → invalidates heatmap cache consumed by FS-04 (Heatmap)

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Student Dashboard] -->|Click Start Assessment| B[Confirmation Modal\nSubject, 10 Qs, 20 min]
  B -->|Click Begin| C[Assessment Screen\nQ1 of 10 + Timer]
  C -->|Next ×9 + Submit or Timer 0:00| D[Results Screen\nScore + Topic Breakdown]
  D -->|Go to Dashboard| A
```

Assessment screen key behaviours:
- One question visible at a time; no back navigation
- Timer displayed top-right, counting down from 20:00
- Selected option highlighted; changeable before Next
- Final question: Next button label changes to Submit
- Timer at 0:00: auto-submit with current selections

### 4.3 Software Interfaces

| Interface | Direction | Protocol / format | Notes |
|-----------|-----------|-------------------|-------|
| `GET /api/assessments/start/:subject` | In | HTTPS / JSON | Bearer token required |
| `POST /api/assessments/submit` | In | HTTPS / JSON | Bearer token required |
| MySQL `assessments`, `assessment_questions`, `results`, `topic_results` | Out | TCP / mysql2 | Transactional writes |
| Redis `leaderboard:{classId}` | Out | TCP / ioredis | ZADD after submit |
| Redis `dashboard:{studentId}` | Out | TCP / ioredis | DEL after submit |
| Redis `heatmap:{classId}` | Out | TCP / ioredis | DEL after submit |
| Socket.io `teacher:{classId}` | Out | WSS / JSON | `new-submission` event |
| Socket.io `manager:{programId}` | Out | WSS / JSON | `new-submission` event |

---

## 5. Data Requirements

### 5.1 Logical Data Model

```
assessments
  id               CHAR(36) PK
  student_id       CHAR(36) FK → users.id
  subject_id       CHAR(36) FK → subjects.id
  started_at       DATETIME
  submitted_at     DATETIME NULL
  is_complete      BOOLEAN DEFAULT FALSE
  time_taken_secs  INT NULL

assessment_questions
  id               CHAR(36) PK
  assessment_id    CHAR(36) FK → assessments.id
  question_id      CHAR(36) FK → questions.id
  question_order   TINYINT (1–10)
  selected_option  CHAR(1) NULL  ('A'|'B'|'C'|'D')
  is_correct       BOOLEAN NULL

results
  id               CHAR(36) PK
  assessment_id    CHAR(36) FK → assessments.id UNIQUE
  student_id       CHAR(36) FK → users.id
  subject_id       CHAR(36) FK → subjects.id
  total_score      TINYINT (0–10)
  total_questions  TINYINT DEFAULT 10
  submitted_at     DATETIME

topic_results
  id               CHAR(36) PK
  result_id        CHAR(36) FK → results.id
  topic_id         CHAR(36) FK → topics.id
  score            TINYINT (0–2)
  total_questions  TINYINT DEFAULT 2

questions
  id               CHAR(36) PK
  topic_id         CHAR(36) FK → topics.id
  difficulty       ENUM('easy','medium','hard')
  question_text    TEXT
  option_a–d       VARCHAR(500)
  correct_option   CHAR(1)  ← never sent to client at start
```

### 5.2 Data Dictionary

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `is_complete` | BOOLEAN | DEFAULT FALSE | Set TRUE on submit; prevents double-submit |
| `selected_option` | CHAR(1) | NULL | NULL = unanswered (timer expired) |
| `total_score` | TINYINT | 0–10 | Count of correct answers |
| `correct_option` | CHAR(1) | NOT NULL | Never exposed in start API response |
| `time_taken_secs` | INT | 0–1200, NULL | Optional; sent by frontend on submit |

### 5.3 Data Lifecycle
- `assessments` rows are created at session start and updated at submit
- `results` and `topic_results` rows are permanent (used for trend / mastery)
- No assessment data is deleted; historical records drive adaptive selection

### 5.5 Privacy and Data Classification
- Individual assessment scores are student PII; accessible only by the student, their teacher, and their program manager
- `correct_option` in the `questions` table is internal data; never exposed via any student-facing endpoint

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-02.1 | Performance | Start assessment response time (p95) | < 500 ms |
| NFR-02.2 | Performance | Submit and score response time (p95) | < 1000 ms (includes DB transaction) |
| NFR-02.3 | Correctness | Scoring accuracy | 100% — unit tested via `scorer.test.ts` |
| NFR-02.4 | Reliability | Duplicate submit prevention | Zero duplicate `results` rows under concurrent load |
| NFR-02.5 | Scalability | Concurrent students starting assessments | 100 simultaneous starts without contention |
| NFR-02.6 | Data integrity | Partial transaction failure | All-or-nothing: if any insert fails, rollback ensures no orphan rows |

---

## 7. System Behavior & Error Handling

### 7.1 State Model — Assessment Session

```mermaid
stateDiagram-v2
  [*] --> NotStarted
  NotStarted --> InProgress : GET /start/:subject (success)
  InProgress --> Submitted : POST /submit (success)
  InProgress --> AutoSubmitted : Timer 0:00 (frontend triggers POST /submit)
  Submitted --> [*]
  AutoSubmitted --> [*]
  NotStarted --> Blocked : Assessment already exists today (409)
```

### 7.2 Error Handling Matrix

| Condition | Trigger | System response | User-facing message |
|-----------|---------|-----------------|---------------------|
| Invalid subject slug | `GET /start/:subject` | HTTP 404 | `"Subject not found."` |
| Already taken today | `GET /start/:subject` | HTTP 409 | `"You have already taken this assessment today."` |
| Assessment not found | `POST /submit` | HTTP 404 | `"Assessment not found."` |
| Wrong student | `POST /submit` | HTTP 403 | `"This assessment does not belong to you."` |
| Already submitted | `POST /submit` | HTTP 409 | `"This assessment has already been submitted."` |
| Zod validation failure | `POST /submit` | HTTP 400 | Field-level validation details |
| DB transaction failure | `POST /submit` | HTTP 500 | `"Something went wrong. Please try again."` |
| < 2 questions at difficulty | Start — fallback | Silently use any difficulty | No user-facing change |

### 7.3 Edge Cases and Boundary Conditions
- Student answers 0 questions (all null) → valid; total score = 0; all topic scores = 0
- Question bank has exactly 2 questions at target difficulty → both are selected (no randomness issue)
- `timeTakenSecs` not sent in body → recorded as NULL in DB; does not affect scoring
- Student in no class (`classId` undefined) → leaderboard update skipped; `rank: null` in response

### 7.4 Fallback / Degraded-mode Behavior
- **Redis unavailable on submit:** Leaderboard update and cache invalidation fail silently (wrapped in try/catch); DB persist succeeds; result is returned to student; rank = null
- **Socket.io unavailable on submit:** Event emission fails silently; DB persist succeeds; teacher/manager feeds miss this event until next submit

---

## 8. Constraints, Assumptions & Risks

### 8.1 Constraints
- `ORDER BY RAND()` in MySQL is O(N) — acceptable with question bank of ≤ 300 rows; not for millions of rows
- The 20-minute timer is client-enforced; the server does not reject submissions after 1200 seconds

### 8.2 Assumptions
- Question bank is pre-seeded with ≥ 10 questions per topic (10 × 5 topics × 3 subjects = 150 questions minimum)
- Each difficulty tier has ≥ 2 questions per topic to avoid permanent fallback for most students

### 8.3 Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| Student opens two tabs and starts two sessions | Duplicate assessment rows | Low | Same-day check catches the second start attempt (409) |
| `ORDER BY RAND()` becomes slow as question bank grows | Slow start response | Low (small bank) | Replace with keyset sampling or Redis queue in v2 |
| Transaction deadlock under high concurrency | Submit fails | Low | Retry logic in service layer (v1.1) |

---

## 9. Verification & Traceability

### 9.1 Verification Methods

| Requirement ID | Verification method | Acceptance criteria reference |
|----------------|---------------------|-------------------------------|
| FR-02.1 – FR-02.11 | Integration test (Supertest) | 3.1.3 |
| FR-02.12 – FR-02.24 | Integration test (Supertest) | 3.2.3 |
| FR-02.16 – FR-02.18 | Unit test (`scorer.test.ts`) | 3.2.3 |
| FR-02.25 – FR-02.30 | Manual UI test | 3.3.3 |
| NFR-02.4 | Concurrent load test (2 simultaneous submits same assessmentId) | Section 6 |

### 9.2 Requirements Traceability Matrix

| FSD ID | Source CRD | Design ref | Test file | Status |
|--------|-----------|------------|-----------|--------|
| FR-02.1–11 | REQ-001–003 | `assessment/engine.ts:startAssessment` | `auth.test.ts` (partial) | Built |
| FR-02.12–24 | REQ-004, REQ-023 | `assessment/engine.ts:submitAssessment` | `scorer.test.ts` | Built |
| FR-02.16–18 | REQ-004 | `assessment/scorer.ts` | `tests/unit/scorer.test.ts` | Built ✅ |
| FR-02.25–30 | REQ-004 | `frontend/student/assessment.html` (Seg 25) | Manual | Not yet built |

---

## 10. Release & Phasing

### 10.1 MVP vs. Later Phases
- **Built (Segments 10–11):** Complete backend — start, adaptive selection, submit, scoring, DB persist, Redis, Socket.io emit
- **Segment 25 (pending):** Frontend assessment screen, timer UI, results screen
- **v1.1:** Resume assessment on reconnect (requires server-side session state in Redis)

### 10.2 Rollout / Migration Plan
- Assessment engine depends on question bank being seeded; `schema.sql` seed must run before first student login
- No feature flags; assessment is enabled for all students from day one

---

## 11. Approval & Sign-Off

| Name | Role | Decision | Date | Comments |
|------|------|----------|------|----------|
| Vignesh P | Author | Pending | — | |
| Manager (TBD) | Stakeholder | Pending | — | |

**Revision history:**

| Date | Version | Author | Change summary |
|------|---------|--------|----------------|
| 2026-06-02 | v1.0 | Vignesh P | Initial draft |
