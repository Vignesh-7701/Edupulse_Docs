# Functional Specification Document
## FS-07 — Manager Visibility & Export (Live Feed · School Drill-Down · PDF Report)

| Field | Details |
|-------|---------|
| Document ID | FS-07 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth & Realtime), FS-06 (Manager Analytics), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the three remaining manager-facing features: the real-time activity feed (Socket.io, cross-school), the school drill-down (read-only class and teacher view), and the PDF program report export. The live feed and drill-down are built; PDF export is a planned "Could" priority feature.

### 1.2 Product / Feature Scope
Managers receive a live stream of all submissions across every school in their program, can drill into any school to see its classes and teacher-level data (read-only), and can export a full PDF report for stakeholder sharing.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3.1, 3.2, 4.1.
- **QA engineers:** Sections 3, 9.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| Manager Live Feed | Socket.io `new-submission` events received on `manager:{programId}` room |
| School Drill-Down | Read-only view of one school's classes, teachers, and student counts |
| PDF Report | Server-generated PDF summarising program performance; "Could" priority (v2) |

### 1.5 References
- CRD REQ-017, REQ-018, REQ-020 | Product Spec §6.5, §6.6, §6.7
- Source: `src/modules/manager/service.ts:getSchoolDetail`, `src/modules/manager/routes.ts`, `src/realtime/socket.ts`

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Manager((Manager Browser)) -->|join-room manager:programId| SocketIO[Socket.io]
  SocketIO -->|new-submission from any school| Manager
  Manager -->|GET /manager/schools/:id| DrillSvc[getSchoolDetail]
  DrillSvc -->|program-scoped query| MySQL[(MySQL)]
  Manager -->|GET /manager/report.pdf\nv2| PDFGen[PDF Generator\nnot yet built]
```

---

## 3. Functional Requirements

### 3.1 Feature: Manager Live Activity Feed

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-07.1 | The manager's browser shall emit `join-room` with value `manager:{programId}` on dashboard load | Must | REQ-017 |
| FR-07.2 | The system shall emit `new-submission` to `manager:{programId}` for every student submission in any school belonging to that program | Must | REQ-017 |
| FR-07.3 | The `new-submission` payload shall include: `studentId`, `studentName`, `subject`, `totalScore`, `totalQuestions`, `weakestTopic`, `timestamp` | Must | REQ-017 |
| FR-07.4 | The assessment engine shall resolve all `programId` values for the submitting student's school in a single SQL query (no N+1) before emitting | Must | REQ-017 |
| FR-07.5 | Feed entries shall appear at the top; the feed shall display up to 50 entries; older entries push off the bottom (client-side) | Should | REQ-017 |
| FR-07.6 | The feed shall show a counter: "X submissions today across Y schools" (client-side aggregation from received events) | Could | REQ-017 |
| FR-07.7 | The manager shall be able to filter the feed by school or by score threshold (client-side filtering of received events) | Could | REQ-017 |
| FR-07.8 | If Socket.io disconnects, the manager feed shall show "Connection lost" and auto-reconnect with the same room | Should | REQ-017 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** the manager's browser is in `manager:{programId}` **WHEN** a student in any school in that program submits **THEN** `new-submission` arrives within 2 seconds
- **GIVEN** a student submits in a school belonging to a different program **WHEN** manager is in their own room **THEN** no event is received
- **GIVEN** a school belongs to two programs **WHEN** a student in that school submits **THEN** both program managers receive the event

---

### 3.2 Feature: School Drill-Down

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-07.9 | The system shall accept `GET /api/manager/schools/:id` and return a read-only view of one school | Must | REQ-018 |
| FR-07.10 | The response shall include: school name, class count, teacher count, total enrolled students, program entry date | Must | REQ-018 |
| FR-07.11 | The response shall include a list of all classes: `className`, `teacherName`, `studentCount`, `classAvgScore` | Must | REQ-018 |
| FR-07.12 | The system shall verify the school belongs to the manager's program via SQL; return HTTP 404 if not (data-level isolation) | Must | REQ-018 |
| FR-07.13 | The drill-down view shall be read-only; managers shall not be able to modify any data from this endpoint | Must | REQ-018 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** a manager requests a school that is NOT in their program **WHEN** `GET /api/manager/schools/:id` is called **THEN** HTTP 404 is returned
- **GIVEN** a school with 4 classes **WHEN** drill-down is loaded **THEN** all 4 classes appear with teacher name, student count, and avg score
- **GIVEN** a class with no submissions **WHEN** drill-down is loaded **THEN** that class has `classAvgScore: null`

---

### 3.3 Feature: Export Program Report (PDF) — Planned v2

#### 3.3.1 Description and Rationale
Managers need to share a formatted PDF report with external stakeholders (government bodies, NGO partners). This is a "Could" priority feature deferred to v2. Specified here for design completeness.

#### 3.3.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-07.14 | The system shall accept `GET /api/manager/report` with query params `?schools=id1,id2&from=YYYY-MM-DD&to=YYYY-MM-DD` | Could | REQ-020 |
| FR-07.15 | The PDF shall include: program name, date range, total schools, participation rate per school, avg scores per subject per school, before/after comparison, weakest topics program-wide | Could | REQ-020 |
| FR-07.16 | PDF generation shall be server-side; the file shall be streamed to the browser as `application/pdf` with `Content-Disposition: attachment` | Could | REQ-020 |
| FR-07.17 | The manager shall be able to select which schools to include and the date range | Could | REQ-020 |

> **Status:** FR-07.14–17 are NOT implemented. No PDF library is included in `package.json`. Scheduled for v2 after frontend completion.

---

### 3.x Use Cases

**UC-MGR-02: Manager monitors live activity and drills into underperforming school**

```mermaid
sequenceDiagram
  actor M as Manager Browser
  participant IO as Socket.io
  participant API as Manager API
  participant DB as MySQL

  M->>IO: emit join-room "manager:prog-001"
  IO-->>M: room-joined

  Note over M,IO: Students submitting across schools
  IO->>M: new-submission { studentName, school, score }
  IO->>M: new-submission { ... }

  Note over M: Manager notices "Westside School" scoring low

  M->>API: GET /manager/schools/sch-westside
  API->>DB: SELECT school detail (WHERE program_id = prog-001)
  API->>DB: SELECT classes + teachers + avg scores
  API-->>M: school detail with class breakdown
```

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Manager Dashboard] --> B[Live Activity Feed\nSocket.io events]
  A --> C[School Benchmarks table\nSee FS-06]
  C -->|Click school name| D[School Drill-Down\nClasses + Teachers + Avgs]
  D --> C
  A -->|Download Report button\nv2| E[PDF Download\nnot yet built]
```

### 4.3 Software Interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| Socket.io `manager:{programId}` | Bidirectional | WSS | join-room + new-submission |
| `GET /api/manager/schools/:id` | In | HTTPS/JSON | Program-scoped |
| MySQL drill-down query | Out | mysql2 | JOIN: classes, users, results, school_programs |
| `GET /api/manager/report` (v2) | In | HTTPS/PDF | Streaming; not yet built |

---

## 5. Data Requirements

### 5.1 Key Entities
- `school_programs` — maps schools to programs; used in Socket.io emit query and drill-down scope check
- `classes` — class list for drill-down
- `users` (role=teacher) — teacher name per class
- `results` — avg score per class

### 5.5 Privacy
- Drill-down shows class-level aggregates; individual student names are NOT shown at the manager level for this endpoint
- PDF report (v2) contains class-level data, not individual student records

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-07.1 | Realtime | Live feed event delivery | < 2 s from submission |
| NFR-07.2 | Security | Cross-program school access | Zero — `program_id` check in SQL |
| NFR-07.3 | Performance | School drill-down response | < 400 ms |
| NFR-07.4 | Scalability | Multi-program emit | One query resolves all programIds; no N+1 |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | Response | Message |
|-----------|----------|---------|
| School not in manager's program | HTTP 404 | `"School not found or is not in your program."` |
| No `programId` in JWT | HTTP 404 | `"You are not assigned to a program yet."` |
| Socket.io emit failure post-submit | Silent catch | Feed misses one event; submission succeeds |
| Socket.io disconnect | Client auto-reconnect every 5s | "Connection lost — attempting to reconnect." |

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Status |
|--------|-----------|------------|--------|
| FR-07.1–8 | REQ-017 | `realtime/socket.ts` + `engine.ts` emit | Built |
| FR-07.9–13 | REQ-018 | `manager/service.ts:getSchoolDetail` | Built |
| FR-07.14–17 | REQ-020 | Not yet built | Planned v2 |

---

## 10. Release & Phasing
- **Built (Segments 16, 19):** Live feed Socket.io + school drill-down endpoint
- **Segment 27 (pending):** Manager live feed UI, drill-down UI
- **v2:** PDF report endpoint (FR-07.14–17)

## 11. Approval & Sign-Off

| Name | Role | Decision | Date |
|------|------|----------|------|
| Vignesh P | Author | Pending | — |

**Revision history:** 2026-06-02 v1.0 — Initial draft
