# Functional Specification Document
## FS-03 — Student Progress & Social (Dashboard · Mastery Map · History · Leaderboard)

| Field | Details |
|-------|---------|
| Document ID | FS-03 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth), FS-02 (Assessment), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the four student-facing views that appear after an assessment is complete: the Student Dashboard (stat cards + subject cards), the Topic Mastery Map (15-topic grid), the Assessment History (paginated list + trend), and the Class Leaderboard (Redis-backed rank). These views are read-only; they reflect data written by FS-02.

### 1.2 Product / Feature Scope
Students can view their overall performance summary, a full 15-topic mastery grid, a paginated history of past assessments with topic breakdowns, and a live-updating class leaderboard. Dashboard data is Redis-cached for 60 seconds and invalidated on each new submission.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3, 4.1, 7.2.
- **QA engineers:** Sections 3, 9.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| Mastery Band | Score category: strong (>70%), developing (40–70%), weak (<40%), not_attempted |
| Streak | Consecutive calendar days with at least one assessment submission |
| Leaderboard | Redis sorted set keyed `leaderboard:{classId}` ranked by overall average score |
| Dashboard Cache | Redis key `dashboard:{studentId}` with 60s TTL; invalidated post-submit |

### 1.5 References
- CRD REQ-005, REQ-006, REQ-007 | Product Spec §4.1, §4.4, §4.5, §4.6
- Source: `src/modules/student/service.ts`, `src/modules/student/routes.ts`, `src/cache/leaderboard.ts`

### 1.6 Conventions
- **SHALL** = mandatory; Requirement IDs: `FR-03.N`

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Student((Student)) -->|GET /student/dashboard| DashSvc[getDashboard]
  Student -->|GET /student/mastery| MasterySvc[getMastery]
  Student -->|GET /student/history| HistSvc[getHistory]
  Student -->|GET /student/leaderboard| LBSvc[getLeaderboard]
  DashSvc -->|Cache-aside| Redis[(Redis\ndashboard cache)]
  DashSvc -->|SQL aggregation| MySQL[(MySQL)]
  LBSvc -->|ZREVRANGE| Redis
  MasterySvc -->|JOIN topics+results| MySQL
  HistSvc -->|Paginated query| MySQL
```

### 2.2 User Classes

| User class | Key needs |
|------------|-----------|
| Student | See personal progress; stay motivated via leaderboard and streak |

---

## 3. Functional Requirements

### 3.1 Student Dashboard

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-03.1 | The system shall accept `GET /api/student/dashboard` and return student info, 4 stat cards, and 3 subject cards | Must | REQ-005 |
| FR-03.2 | Stat cards shall include: `overallAvg` (avg total_score across all results), `totalAssessments`, `streak` (consecutive days), `rank` (from Redis) | Must | REQ-005 |
| FR-03.3 | Subject cards shall include per subject: `attemptCount`, `avgScore`, `lastScore`, `lastAttempt` | Must | REQ-005 |
| FR-03.4 | The system shall attempt to read from Redis cache (`dashboard:{studentId}`) before querying MySQL; on cache miss, query MySQL and write result to Redis with 60s TTL | Must | REQ-005 |
| FR-03.5 | If the student has no assessments, all numeric stats shall be `0` or `null`; no error shall be thrown | Must | REQ-005 |
| FR-03.6 | Streak shall count consecutive calendar days with at least one submission, starting from today or yesterday; a gap breaks the streak to 0 | Must | REQ-005 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a student with 5 assessments across 3 consecutive days **WHEN** dashboard is loaded **THEN** `streak: 3` and `totalAssessments: 5` are returned
- **GIVEN** dashboard was cached **WHEN** requested again within 60s **THEN** Redis is hit, MySQL is not queried
- **GIVEN** a student with no assessments **WHEN** dashboard is loaded **THEN** all scores are 0 and no error

---

### 3.2 Topic Mastery Map

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-03.7 | The system shall accept `GET /api/student/mastery` and return all 15 topics grouped by subject | Must | REQ-005 |
| FR-03.8 | Each topic shall include `topicId`, `topicName`, `attemptCount`, `avgPercent` (null if never attempted), `lastAttempt`, `band` | Must | REQ-005 |
| FR-03.9 | Band assignment rule: `avgPercent > 70` → `strong`; `40–70` → `developing`; `< 40` → `weak`; null → `not_attempted` | Must | REQ-005 |
| FR-03.10 | Topics shall be grouped under their subject and ordered by `display_order` | Must | REQ-005 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** a student who scored 80% avg on Fractions **WHEN** mastery is loaded **THEN** Fractions topic has `band: "strong"`
- **GIVEN** a student who never attempted Science topics **WHEN** mastery is loaded **THEN** all 5 Science topics have `band: "not_attempted"` and `avgPercent: null`

---

### 3.3 Assessment History

#### 3.3.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-03.11 | The system shall accept `GET /api/student/history` with optional query params `?page=1&limit=10&subject=mathematics` | Must | REQ-006 |
| FR-03.12 | Each history row shall include: `subject`, `totalScore`, `totalQuestions`, `submittedAt`, `timeTakenSecs`, `topicBreakdown` (5 rows) | Must | REQ-006 |
| FR-03.13 | The response shall include pagination metadata: `total`, `page`, `limit`, `totalPages` | Must | REQ-006 |
| FR-03.14 | Topic breakdown for all results on the current page shall be fetched in a single query (no N+1) | Must | REQ-006 |
| FR-03.15 | Maximum `limit` per request shall be 50; minimum 1; default 10 | Must | REQ-006 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** 25 history entries **WHEN** `?page=1&limit=10` is requested **THEN** 10 rows are returned, `totalPages: 3`
- **GIVEN** `?subject=mathematics` **WHEN** history is loaded **THEN** only Mathematics assessments are returned

---

### 3.4 Class Leaderboard

#### 3.4.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-03.16 | The system shall accept `GET /api/student/leaderboard` and return the class leaderboard from Redis sorted set `leaderboard:{classId}` | Must | REQ-007 |
| FR-03.17 | Each leaderboard entry shall include: `rank`, `studentId`, `name`, `avgScore`, `isCurrentUser` (boolean) | Must | REQ-007 |
| FR-03.18 | The current student's row shall have `isCurrentUser: true` | Must | REQ-007 |
| FR-03.19 | Student names shall be fetched from MySQL in a single `IN` query; not per-student (no N+1) | Must | REQ-007 |
| FR-03.20 | If no students have submitted, the response shall include `entries: []` and a message | Must | REQ-007 |
| FR-03.21 | The leaderboard shall update within 3 seconds of any student's assessment submission (driven by FS-02 ZADD) | Must | REQ-007 |

#### 3.4.3 Acceptance Criteria
- **GIVEN** 3 students with avg scores 8.5, 7.0, 5.5 **WHEN** leaderboard is fetched by the student with 7.0 **THEN** that student has `rank: 2` and `isCurrentUser: true`
- **GIVEN** a student submits an assessment raising their avg **WHEN** leaderboard is fetched **THEN** updated rank is reflected within 3 seconds

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Student Dashboard\nStat cards + Subject cards] --> B[Start Assessment\nSee FS-02]
  A --> C[Mastery Map\n15-topic grid]
  A --> D[History\nPaginated list]
  A --> E[Leaderboard\nRanked class list]
  C --> A
  D --> A
  E --> A
```

### 4.3 Software Interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| `GET /api/student/dashboard` | In | HTTPS/JSON | Redis cache-aside; 60s TTL |
| `GET /api/student/mastery` | In | HTTPS/JSON | Always fresh from MySQL |
| `GET /api/student/history` | In | HTTPS/JSON | Paginated; pool.query for LIMIT/OFFSET |
| `GET /api/student/leaderboard` | In | HTTPS/JSON | Redis ZREVRANGE |
| Redis `dashboard:{studentId}` | Out | ioredis | GET/SET/DEL |
| Redis `leaderboard:{classId}` | Out | ioredis | ZREVRANGE + name lookup from MySQL |

---

## 5. Data Requirements

### 5.1 Key Entities
- `results` — one row per submitted assessment (source for dashboard stats)
- `topic_results` — 5 rows per result (source for mastery map)
- `users` — name lookup for leaderboard
- Redis `leaderboard:{classId}` sorted set (source for rank)
- Redis `dashboard:{studentId}` string (cache)

### 5.5 Privacy
- Students see ONLY their own mastery, history, and stats
- Leaderboard shows only `name` and `avgScore` for other students — no topic breakdown

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-03.1 | Performance | Dashboard response (cache hit) | < 50 ms |
| NFR-03.2 | Performance | Dashboard response (cache miss, MySQL) | < 300 ms |
| NFR-03.3 | Performance | Mastery map response | < 300 ms |
| NFR-03.4 | Performance | History page response | < 400 ms |
| NFR-03.5 | Correctness | Streak calculation | 100% accurate per unit test |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | Trigger | Response | Message |
|-----------|---------|----------|---------|
| Student has no `classId` | `GET /leaderboard` | HTTP 404 | `"You are not assigned to a class yet."` |
| Student has zero history | `GET /history` | HTTP 200 | `{ data: [], total: 0, totalPages: 0 }` |
| Redis unavailable | `GET /dashboard` | Cache miss → MySQL fallback | Transparent to user |
| Redis unavailable | `GET /leaderboard` | Returns empty leaderboard | `"No submissions yet."` |

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Test | Status |
|--------|-----------|------------|------|--------|
| FR-03.1–6 | REQ-005 | `student/service.ts:getDashboard` | Manual | Built |
| FR-03.7–10 | REQ-005 | `student/service.ts:getMastery` | Manual | Built |
| FR-03.11–15 | REQ-006 | `student/service.ts:getHistory` | Manual | Built |
| FR-03.16–21 | REQ-007 | `student/service.ts:getLeaderboard` | Manual | Built |

---

## 10. Release & Phasing
- **Built (Segment 14):** All 4 backend endpoints
- **Segment 25 (pending):** Student dashboard UI, mastery map UI, history UI, leaderboard UI

## 11. Approval & Sign-Off

| Name | Role | Decision | Date |
|------|------|----------|------|
| Vignesh P | Author | Pending | — |

**Revision history:**

| Date | Version | Author | Summary |
|------|---------|--------|---------|
| 2026-06-02 | v1.0 | Vignesh P | Initial draft |
