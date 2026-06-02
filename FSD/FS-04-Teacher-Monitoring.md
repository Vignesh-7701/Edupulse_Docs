# Functional Specification Document
## FS-04 — Teacher Monitoring (Dashboard · Heatmap · Live Feed · Student Detail)

| Field | Details |
|-------|---------|
| Document ID | FS-04 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth & Realtime), FS-02 (Assessment), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies all teacher read-only monitoring features: the Teacher Dashboard (class stats and trend), the Learning Gap Heatmap (topic × student grid), the Live Submission Feed (Socket.io), and the Individual Student Detail view. These features allow teachers to understand class-level and student-level performance in real time without manual data processing.

### 1.2 Product / Feature Scope
Teachers can see class statistics and a 6-week trend, a colour-coded heatmap showing every student's performance per topic, a live feed updating instantly on student submissions, and a full drill-down profile for any individual student.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3, 4.1, 7.2.
- **QA engineers:** Sections 3, 9.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| Heatmap | A topic × student matrix; rows = topics (grouped by subject), columns = students; cells show avg score % |
| Heatmap Cache | Redis key `heatmap:{classId}` with 30s TTL; invalidated on any class submission |
| Mastery Band | strong (>70%), developing (40–70%), weak (<40%), not_attempted |
| Live Feed | Socket.io event stream of `new-submission` events received by the teacher's browser |
| Weekly Trend | 6-week rolling class average score chart data |

### 1.5 References
- CRD REQ-008, REQ-009, REQ-010, REQ-011 | Product Spec §5.1–5.4
- Source: `src/modules/teacher/service.ts`, `src/modules/teacher/routes.ts`

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Teacher((Teacher Browser)) -->|GET /teacher/dashboard| DashSvc[getDashboard]
  Teacher -->|GET /teacher/heatmap| HeatSvc[getHeatmap]
  Teacher -->|GET /teacher/student/:id| DetailSvc[getStudentDetail]
  Teacher -->|join-room teacher:classId| SocketIO[Socket.io]
  SocketIO -->|new-submission| Teacher
  HeatSvc -->|Redis GET/SET| Redis[(Redis\nheatmap cache 30s)]
  DashSvc -->|4 SQL queries| MySQL[(MySQL)]
  HeatSvc -->|CROSS-JOIN query| MySQL
  DetailSvc -->|student-scoped queries| MySQL
```

### 2.2 User Classes

| User class | Key needs |
|------------|-----------|
| Teacher | Real-time class visibility; identify struggling students without manual work |

---

## 3. Functional Requirements

### 3.1 Teacher Dashboard

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-04.1 | The system shall accept `GET /api/teacher/dashboard` and return class info, aggregate stats, 6-week weekly trend, and not-attempted list | Must | REQ-008 |
| FR-04.2 | Class info shall include: `className`, `grade`, `academicYear`, `schoolName`, `totalStudents` | Must | REQ-008 |
| FR-04.3 | Aggregate stats shall include: `classAvg` (avg total_score across all class results), `totalAssessments`, `activeThisWeek` (distinct students who submitted in last 7 days) | Must | REQ-008 |
| FR-04.4 | Weekly trend shall return up to 6 data points: `year`, `week` (ISO week number), `avgScore`, `submissionCount` | Must | REQ-008 |
| FR-04.5 | Not-attempted list shall return all students in the class who have NO submission in the last 7 days | Must | REQ-008 |
| FR-04.6 | All queries shall be scoped to `classId` from `req.user`; no cross-class data shall be returned | Must | REQ-008 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a class of 30 students where 20 submitted this week **WHEN** dashboard is loaded **THEN** `activeThisWeek: 20`, not-attempted list has 10 students
- **GIVEN** a teacher with no `classId` in JWT **WHEN** loading dashboard **THEN** HTTP 404 is returned
- **GIVEN** 8 weeks of data **WHEN** dashboard is loaded **THEN** weekly trend returns only the last 6 weeks

---

### 3.2 Learning Gap Heatmap

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-04.7 | The system shall accept `GET /api/teacher/heatmap` and return a topic × student score matrix for the teacher's class | Must | REQ-009 |
| FR-04.8 | The response shall include: a `students` array (column headers) and a `subjects` array; each subject contains 5 topics; each topic contains one cell per student with `avgPct` and `band` | Must | REQ-009 |
| FR-04.9 | The system shall attempt to read from Redis `heatmap:{classId}` (30s TTL) before querying MySQL | Must | REQ-009 |
| FR-04.10 | On cache miss, the system shall run a single aggregation query joining `users`, `results`, `topic_results`, `topics`, and `subjects` | Must | REQ-009 |
| FR-04.11 | A student-topic cell with no submissions shall have `avgPct: null` and `band: "not_attempted"` | Must | REQ-009 |
| FR-04.12 | Band assignment rule: `avgPct > 70` → `strong`; `40–70` → `developing`; `< 40` → `weak`; null → `not_attempted` | Must | REQ-009 |
| FR-04.13 | The heatmap cache shall be invalidated (DEL) on every submission from any student in the class (done by FS-02 `submitAssessment`) | Must | REQ-009 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** student A scored 45% avg on Fractions **WHEN** heatmap is loaded **THEN** that cell has `avgPct: 45`, `band: "developing"`
- **GIVEN** a student never attempted English topics **WHEN** heatmap is loaded **THEN** all 5 English cells for that student have `avgPct: null`, `band: "not_attempted"`
- **GIVEN** a student submits an assessment **WHEN** teacher loads heatmap after > 30s **THEN** updated scores are reflected (cache was invalidated)

---

### 3.3 Live Submission Feed

#### 3.3.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-04.14 | The teacher's browser shall emit `join-room` with value `teacher:{classId}` upon dashboard load | Must | REQ-010 |
| FR-04.15 | The system shall emit `new-submission` to `teacher:{classId}` after every successful student submission | Must | REQ-010 |
| FR-04.16 | The `new-submission` payload shall include: `studentId`, `studentName`, `subject`, `totalScore`, `totalQuestions`, `weakestTopic`, `timestamp` | Must | REQ-010 |
| FR-04.17 | New feed entries shall appear at the top of the feed panel without page refresh | Must | REQ-010 |
| FR-04.18 | The feed shall show entries from the current day only; it resets at midnight (client-side filter) | Should | REQ-010 |
| FR-04.19 | A live indicator (green dot + "Live" label) shall be shown when the Socket.io connection is active | Should | REQ-010 |
| FR-04.20 | On Socket.io disconnect, the feed shall show "Connection lost — attempting to reconnect" and auto-reconnect | Should | REQ-010 |
| FR-04.21 | Clicking a feed entry shall navigate to that student's individual detail view | Should | REQ-010 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** teacher's browser is in the `teacher:{classId}` room **WHEN** a student in the class submits **THEN** `new-submission` event arrives at the teacher's browser within 2 seconds
- **GIVEN** a student from a different class submits **WHEN** teacher is in their own class room **THEN** no event is received

---

### 3.4 Individual Student Detail View

#### 3.4.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-04.22 | The system shall accept `GET /api/teacher/student/:id` and return a full profile for that student | Must | REQ-011 |
| FR-04.23 | The response shall include: student info (name, class, school, last active), overall stats, mastery map (15 topics), last 10 assessment results | Must | REQ-011 |
| FR-04.24 | The system shall verify the student's `class_id` matches the teacher's `classId` from JWT; return HTTP 404 if not (data-level access control) | Must | REQ-011 |
| FR-04.25 | Weak topics shall be flagged: any topic where the student has averaged < 40% across ≥ 2 attempts | Should | REQ-011 |

#### 3.4.3 Acceptance Criteria
- **GIVEN** a teacher with `classId = cls-001` **WHEN** they request `GET /api/teacher/student/:id` for a student in `cls-002` **THEN** HTTP 404 is returned
- **GIVEN** a student with 3 Fractions attempts averaging 35% **WHEN** student detail is loaded **THEN** Fractions is flagged as weak

---

### 3.x Use Cases

**UC-TEACH-01: Teacher checks class performance after a school day**
1. Teacher opens dashboard → sees `activeThisWeek`, `classAvg`, not-attempted list
2. Teacher navigates to heatmap → identifies Geometry row is mostly red across all students
3. Teacher clicks on weakest student → sees individual profile and 3 consecutive weak Geometry scores
4. Teacher returns to dashboard with an action plan

```mermaid
sequenceDiagram
  actor T as Teacher Browser
  participant API as Teacher API
  participant DB as MySQL
  participant R as Redis
  participant IO as Socket.io

  T->>IO: emit join-room "teacher:cls-001"
  IO-->>T: room-joined

  T->>API: GET /teacher/dashboard
  API->>DB: 4 queries (class info, stats, trend, not-attempted)
  API-->>T: dashboard data

  T->>API: GET /teacher/heatmap
  API->>R: GET heatmap:cls-001
  R-->>API: (cache miss)
  API->>DB: aggregation query
  API->>R: SET heatmap:cls-001 EX 30
  API-->>T: heatmap data

  Note over T,IO: Meanwhile — student submits
  IO->>T: new-submission { studentName, subject, score }

  T->>API: GET /teacher/student/:id
  API->>DB: student-scoped queries (check class_id)
  API-->>T: full student profile
```

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Teacher Dashboard\nStats + Trend + Not-Attempted] --> B[Heatmap\ntopic×student grid]
  A --> C[Live Feed Panel\nSocket.io events]
  A --> D[Individual Student View\nMastery + History]
  B --> D
  C --> D
  D --> A
```

### 4.3 Software Interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| `GET /api/teacher/dashboard` | In | HTTPS/JSON | 4 MySQL queries |
| `GET /api/teacher/heatmap` | In | HTTPS/JSON | Redis cache-aside 30s |
| `GET /api/teacher/student/:id` | In | HTTPS/JSON | Class-scoped |
| Socket.io `teacher:{classId}` room | Bidirectional | WSS | join-room + new-submission |
| Redis `heatmap:{classId}` | Out | ioredis | GET/SET/DEL |
| MySQL various joins | Out | mysql2 | Read-only |

---

## 5. Data Requirements

### 5.1 Key Entities
- `users` (role=student, class_id=classId) — students in the class
- `results`, `topic_results` — performance data
- `classes`, `schools` — context for dashboard header
- Redis `heatmap:{classId}` — cached heatmap JSON

### 5.5 Privacy
- Teachers can only see students in their own class (enforced at JWT + SQL level)
- Student PII (name, class) is visible to the class teacher only

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-04.1 | Performance | Heatmap response (cache hit) | < 50 ms |
| NFR-04.2 | Performance | Heatmap response (cache miss, complex query) | < 3 s |
| NFR-04.3 | Realtime | Live feed event delivery | < 2 s from submission |
| NFR-04.4 | Security | Cross-class data access | Zero — enforced at SQL level |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | Response | Message |
|-----------|----------|---------|
| No `classId` in JWT | HTTP 404 | `"You are not assigned to a class yet."` |
| Student not in teacher's class | HTTP 404 | `"Student not found or is not in your class."` |
| Redis unavailable | Cache miss → MySQL fallback | Transparent; heatmap loads slower |
| Socket.io disconnect | Client auto-reconnect | "Connection lost — attempting to reconnect." |

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Status |
|--------|-----------|------------|--------|
| FR-04.1–6 | REQ-008 | `teacher/service.ts:getDashboard` | Built |
| FR-04.7–13 | REQ-009 | `teacher/service.ts:getHeatmap` | Built |
| FR-04.14–21 | REQ-010 | `realtime/socket.ts` + `engine.ts` | Built |
| FR-04.22–25 | REQ-011 | `teacher/service.ts:getStudentDetail` | Built |

---

## 10. Release & Phasing
- **Built (Segments 12, 15, 16):** All backend endpoints + Socket.io events
- **Segment 26 (pending):** Teacher dashboard UI, heatmap UI, live feed panel, student detail page

## 11. Approval & Sign-Off

| Name | Role | Decision | Date |
|------|------|----------|------|
| Vignesh P | Author | Pending | — |

**Revision history:** 2026-06-02 v1.0 — Initial draft
