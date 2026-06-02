# Functional Specification Document
## FS-06 — Manager Analytics (Dashboard · Benchmarks · Effectiveness · Participation)

| Field | Details |
|-------|---------|
| Document ID | FS-06 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth & Realtime), FS-02 (Assessment), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the four manager analytics endpoints: the program-level overview dashboard, school benchmarks ranking, program effectiveness comparison (before vs after), and participation tracking. All four are read-only and scoped to the manager's program.

### 1.2 Product / Feature Scope
Managers can see program-wide headline statistics, rank schools by assessment performance, measure whether the program has improved scores since its start date, and track weekly participation rates per school. All data is scoped to `programId` from the manager's JWT.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3, 4.1, 7.
- **QA engineers:** Sections 3, 9.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| Program | A named initiative managed by one or more managers, containing multiple schools |
| school_programs | Join table: school ↔ program (one school can belong to multiple programs) |
| Flag | Boolean field indicating a school is underperforming (avg < 50% OR participation < 40%) |
| Effectiveness | Before vs after comparison of avg scores relative to `programs.start_date` |
| Conditional Aggregation | `AVG(CASE WHEN condition THEN value END)` — MySQL pattern for computing two aggregates in one query |
| Participation Rate | (Students who submitted ≥ 1 assessment in a given week) ÷ (total enrolled students) × 100 |

### 1.5 References
- CRD REQ-014, REQ-015, REQ-016, REQ-019 | Product Spec §6.1–6.4
- Source: `src/modules/manager/service.ts`, `src/modules/manager/routes.ts`
- Thresholds: `SCORE_FLAG_THRESHOLD = 50`, `PARTICIPATION_FLAG_THRESHOLD = 40`

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Manager((Manager Browser)) -->|GET /manager/overview| OvSvc[getOverview]
  Manager -->|GET /manager/benchmarks| BmSvc[getBenchmarks]
  Manager -->|GET /manager/effectiveness| EffSvc[getEffectiveness]
  Manager -->|GET /manager/participation| ParSvc[getParticipation]
  OvSvc -->|3 queries: program, stats, schools| MySQL[(MySQL)]
  BmSvc -->|2 queries: school avgs, weakest topics| MySQL
  EffSvc -->|conditional aggregation query| MySQL
  ParSvc -->|WEEK() aggregation query| MySQL
```

### 2.2 Key Constraints
- Every query includes `WHERE sp.program_id = ?` (or equivalent) using `programId` from `req.user`
- A manager cannot access data from a program they are not assigned to (data-level isolation)
- Flagging thresholds (50% score, 40% participation) are defined as constants in the service file; changing them requires only a single code edit

---

## 3. Functional Requirements

### 3.1 Manager Overview Dashboard

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-06.1 | The system shall accept `GET /api/manager/overview` and return program info, program-wide aggregate stats, and one summary row per school | Must | REQ-014 |
| FR-06.2 | Program info shall include: `id`, `name`, `description`, `startDate` | Must | REQ-014 |
| FR-06.3 | Program stats shall include: `totalSchools`, `totalTeachers`, `totalStudents`, `overallAvg` (avg score % across all results in the program), `activeThisWeek` | Must | REQ-014 |
| FR-06.4 | Each school summary shall include: `schoolId`, `schoolName`, `studentCount`, `avgScore`, `activeThisWeek`, `flag` | Must | REQ-014 |
| FR-06.5 | `flag` shall be `true` if `avgScore < SCORE_FLAG_THRESHOLD (50%)` | Must | REQ-014 |
| FR-06.6 | Schools with no submissions shall have `avgScore: null` and `flag: false` | Must | REQ-014 |
| FR-06.7 | Schools shall be ordered: non-null avg scores descending, then null avg scores last | Must | REQ-014 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a program with 3 schools, 2 with scores 40% and 60%, 1 with no data **WHEN** overview is loaded **THEN** school at 40% has `flag: true`, school at 60% has `flag: false`, school with no data has `avgScore: null`, `flag: false`
- **GIVEN** a manager with no `programId` **WHEN** loading overview **THEN** HTTP 404 is returned

---

### 3.2 School Benchmarks

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-06.8 | The system shall accept `GET /api/manager/benchmarks` and return all schools ranked by average score with their weakest topic | Must | REQ-014 |
| FR-06.9 | Each benchmark row shall include: `schoolId`, `schoolName`, `studentCount`, `avgScore` (null if no submissions), `weakestTopic` (null if no submissions) | Must | REQ-014 |
| FR-06.10 | The weakest topic per school shall be computed without N+1 queries: one query fetches all (school, topic, avg) rows ordered ASC; TypeScript picks the first row per school | Must | REQ-014 |
| FR-06.11 | Schools with no submissions shall appear at the bottom of the ranking | Must | REQ-014 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** School A has avg Algebra = 25% (lowest) and avg Fractions = 60% **WHEN** benchmarks are loaded **THEN** `weakestTopic: "Algebra"` for School A
- **GIVEN** School B has no submissions **WHEN** benchmarks are loaded **THEN** School B appears at the bottom with `avgScore: null`, `weakestTopic: null`

---

### 3.3 Program Effectiveness

#### 3.3.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-06.12 | The system shall accept `GET /api/manager/effectiveness` and return per-school before-vs-after score comparison using `programs.start_date` | Must | REQ-015 |
| FR-06.13 | "Before" avg shall be `AVG(total_score)` for all results where `submitted_at < start_date` | Must | REQ-015 |
| FR-06.14 | "After" avg shall be `AVG(total_score)` for all results where `submitted_at >= start_date` | Must | REQ-015 |
| FR-06.15 | Both averages shall be computed in a single SQL query using conditional aggregation (no separate queries per period) | Must | REQ-015 |
| FR-06.16 | If a school has no data before `start_date`, `avgBefore` shall be `null` | Must | REQ-015 |
| FR-06.17 | Each row shall include: `schoolId`, `schoolName`, `avgBefore`, `avgAfter`, `improvement` (avgAfter − avgBefore; null if either is null) | Must | REQ-015 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** School A had avg 5.0 before start_date and 7.5 after **WHEN** effectiveness is loaded **THEN** `avgBefore: 5.0`, `avgAfter: 7.5`, `improvement: 2.5`
- **GIVEN** School B has no data before start_date **WHEN** effectiveness is loaded **THEN** `avgBefore: null`, `improvement: null`

---

### 3.4 Participation Tracking

#### 3.4.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-06.18 | The system shall accept `GET /api/manager/participation` and return weekly participation rates per school over the last 6 weeks | Must | REQ-016 |
| FR-06.19 | Participation rate for a school in a week = (distinct students who submitted ≥ 1 assessment that week) ÷ (total enrolled students in that school) × 100 | Must | REQ-016 |
| FR-06.20 | Each data point shall include: `schoolId`, `schoolName`, `year`, `week` (ISO week number), `participationPct`, `submittingStudents`, `totalStudents` | Must | REQ-016 |
| FR-06.21 | Weeks with `participationPct < PARTICIPATION_FLAG_THRESHOLD (40%)` shall have `flag: true` | Must | REQ-016 |
| FR-06.22 | Weeks with zero submissions shall not appear as rows (MySQL WHERE clause filters to only weeks with data) | Must | REQ-016 |

#### 3.4.3 Acceptance Criteria
- **GIVEN** School A has 30 enrolled students and 10 submitted in week 22 **WHEN** participation is loaded **THEN** that data point shows `participationPct: 33.3`, `flag: true`
- **GIVEN** a week with zero submissions **WHEN** participation is loaded **THEN** that week does not appear as a row

---

### 3.x Use Cases

**UC-MGR-01: Manager reviews program health after 4 weeks**

```mermaid
sequenceDiagram
  actor M as Manager Browser
  participant API as Manager API
  participant DB as MySQL

  M->>API: GET /manager/overview
  API->>DB: SELECT program info
  API->>DB: SELECT program-wide stats (conditional aggregation)
  API->>DB: SELECT school summaries
  API-->>M: overview with flags

  M->>API: GET /manager/benchmarks
  API->>DB: SELECT school avgs (ORDER BY avg_score IS NULL, avg_score DESC)
  API->>DB: SELECT all school+topic avgs (ORDER BY school, avg ASC)
  API-->>M: ranked schools with weakest topics

  M->>API: GET /manager/effectiveness
  API->>DB: SELECT AVG(CASE WHEN before/after) GROUP BY school
  API-->>M: before/after comparison per school

  M->>API: GET /manager/participation
  API->>DB: SELECT WEEK(), participation% GROUP BY school, week
  API-->>M: 6-week participation trend
```

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Manager Dashboard\nProgram stats + School table with flags] --> B[School Benchmarks\nRanked table with weakest topics]
  A --> C[Program Effectiveness\nBefore vs After table]
  A --> D[Participation Tracking\nWeekly rates per school]
  B --> E[School Drill-Down\nSee FS-07]
```

### 4.3 Software Interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| `GET /api/manager/overview` | In | HTTPS/JSON | 3 SQL queries |
| `GET /api/manager/benchmarks` | In | HTTPS/JSON | 2 SQL queries; N+1 avoided |
| `GET /api/manager/effectiveness` | In | HTTPS/JSON | 1 conditional aggregation query |
| `GET /api/manager/participation` | In | HTTPS/JSON | 1 WEEK() aggregation query |
| MySQL (`school_programs`, `schools`, `users`, `results`) | Out | mysql2 | Read-only; all scoped to programId |

---

## 5. Data Requirements

### 5.1 Key Entities
- `programs` — `start_date` used for effectiveness comparison
- `school_programs` — join table; school can belong to multiple programs
- `schools`, `users`, `results`, `topic_results` — performance data

### 5.5 Privacy
- Manager sees aggregated school-level data; individual student names/scores are NOT returned by these four endpoints (individual data is only in School Drill-Down, FS-07)
- All data is scoped to `programId` from JWT; no cross-program leakage

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-06.1 | Performance | Overview response | < 500 ms |
| NFR-06.2 | Performance | Benchmarks response | < 600 ms (2 queries including topic ranking) |
| NFR-06.3 | Performance | Effectiveness response | < 500 ms (single conditional aggregation) |
| NFR-06.4 | Security | Cross-program data access | Zero — programId from JWT, not URL |
| NFR-06.5 | Correctness | Effectiveness calculation | `improvement` correctly null when either period has no data |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | Response | Message |
|-----------|----------|---------|
| No `programId` in JWT | HTTP 404 | `"You are not assigned to a program yet."` |
| Program not found in DB | HTTP 404 | `"Program not found."` |
| School with no submissions | HTTP 200 | `avgScore: null`; not an error |
| No data before start_date | HTTP 200 | `avgBefore: null`, `improvement: null` |

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Status |
|--------|-----------|------------|--------|
| FR-06.1–7 | REQ-014 | `manager/service.ts:getOverview` | Built |
| FR-06.8–11 | REQ-014 | `manager/service.ts:getBenchmarks` | Built |
| FR-06.12–17 | REQ-015 | `manager/service.ts:getEffectiveness` | Built |
| FR-06.18–22 | REQ-016 | `manager/service.ts:getParticipation` | Built |

---

## 10. Release & Phasing
- **Built (Segment 19):** All 4 endpoints complete
- **Segment 27 (pending):** Manager dashboard UI, benchmarks table, effectiveness view, participation chart

## 11. Approval & Sign-Off

| Name | Role | Decision | Date |
|------|------|----------|------|
| Vignesh P | Author | Pending | — |

**Revision history:** 2026-06-02 v1.0 — Initial draft
