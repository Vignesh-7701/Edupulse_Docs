# Functional Specification Document
## FS-05 — Teacher Actions (Assign Assessment · Download Class Report)

| Field | Details |
|-------|---------|
| Document ID | FS-05 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth & Realtime), FS-04 (Teacher Monitoring), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the two teacher write-actions: assigning an assessment to students (with real-time notification) and downloading a class performance report as a streamed CSV file. These are the only teacher endpoints that modify data or produce file output.

### 1.2 Product / Feature Scope
A teacher can assign a subject assessment to the whole class, specific students, or a filtered group; targeted students receive a Socket.io notification. Teachers can also export a CSV of all topic-level scores for every student in their class, streamed directly to the browser.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **Frontend engineers:** Sections 3.1 (assign flow), 3.2 (CSV download trigger), 4.1.
- **QA engineers:** Sections 3, 7, 9.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| Assignment | A record in the `assignments` table linking a teacher to a subject with a due date |
| Assignment Target | A row in `assignment_targets` linking one assignment to one student |
| CSV Stream | Response written row-by-row to the HTTP socket using `res.write()` and `res.end()` |
| Pending Assignment | An assignment where `due_at` is in the future and the student has not yet submitted |

### 1.5 References
- CRD REQ-012, REQ-013, REQ-024 | Product Spec §5.5, §5.6
- Source: `src/modules/teacher/service.ts:assignAssessment`, `src/modules/teacher/routes.ts`

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Teacher((Teacher Browser)) -->|POST /teacher/assign| AssignSvc[assignAssessment]
  Teacher -->|GET /teacher/report| ReportSvc[getReport]
  AssignSvc -->|INSERT assignments + targets| MySQL[(MySQL)]
  AssignSvc -->|emit assigned-assessment| SocketIO[Socket.io\nstudent rooms]
  ReportSvc -->|SELECT all students + 15 topics| MySQL
  ReportSvc -->|Stream CSV rows| Teacher
  SocketIO -->|assigned-assessment event| StudentBrowsers((Student Browsers))
```

### 2.2 User Classes

| User class | Key needs |
|------------|-----------|
| Teacher | Target remediation; export class data for admin |
| Student | Receive real-time notification of assigned assessment |

---

## 3. Functional Requirements

### 3.1 Feature: Assign Assessment

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-05.1 | The system shall accept `POST /api/teacher/assign` with `subjectId`, `studentIds` (string array), optional `note`, and `dueAt` (ISO 8601 datetime) | Must | REQ-012 |
| FR-05.2 | The system shall validate the body using Zod; return HTTP 400 if invalid | Must | REQ-012 |
| FR-05.3 | The system shall verify the subject exists; return HTTP 404 if not | Must | REQ-012 |
| FR-05.4 | The system shall verify all `studentIds` belong to the teacher's class (SQL check); return HTTP 400 if any student is outside the class | Must | REQ-012 |
| FR-05.5 | The system shall insert one row in `assignments` and one row in `assignment_targets` per student in a single MySQL transaction | Must | REQ-012 |
| FR-05.6 | The system shall emit `assigned-assessment` event to `student:{studentId}` Socket.io room for each targeted student after successful DB insert | Should | REQ-024 |
| FR-05.7 | The `assigned-assessment` payload shall include: `assignmentId`, `subjectId`, `subjectName`, `note`, `dueAt` | Should | REQ-024 |
| FR-05.8 | The system shall return HTTP 201 with the assignment record and count of targeted students | Must | REQ-012 |
| FR-05.9 | A student shall not be assignable for the same subject if they already have a pending (unfulfilled, non-expired) assignment for that subject | Should | REQ-012 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a valid assign body with 5 student IDs all in the teacher's class **WHEN** `POST /api/teacher/assign` is called **THEN** 1 `assignments` row and 5 `assignment_targets` rows are created, HTTP 201 returned
- **GIVEN** one `studentId` belonging to a different class **WHEN** assign is called **THEN** HTTP 400 is returned and no DB rows are inserted (transaction rolled back)
- **GIVEN** a student's browser is in `student:{studentId}` Socket.io room **WHEN** they are assigned **THEN** `assigned-assessment` event arrives within 2 seconds
- **GIVEN** a teacher with no `classId` **WHEN** calling assign **THEN** HTTP 404 is returned

#### 3.1.4 Business Rules
- `dueAt` must be in the future at time of assignment
- `teacherId` is taken from `req.user.userId`; it cannot be set by the request body
- A socket emit failure shall not cause the HTTP response to fail; assignment is saved regardless

---

### 3.2 Feature: Download Class Report (CSV)

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-05.10 | The system shall accept `GET /api/teacher/report` and stream a CSV file response | Must | REQ-013 |
| FR-05.11 | The CSV shall have a header row: `Student Name`, `Class`, one column per topic (format: `{Subject} — {Topic}`), `Overall Average (%)` | Must | REQ-013 |
| FR-05.12 | The CSV shall have one data row per student in the class | Must | REQ-013 |
| FR-05.13 | Each topic column shall contain the student's average score percentage for that topic (0–100), or empty string if never attempted | Must | REQ-013 |
| FR-05.14 | `Overall Average (%)` shall be the average across all the student's submitted assessments | Must | REQ-013 |
| FR-05.15 | The response shall set `Content-Type: text/csv; charset=utf-8` and `Content-Disposition: attachment; filename="class-report.csv"` | Must | REQ-013 |
| FR-05.16 | The system shall stream the CSV using `res.write()` per row and `res.end()` at completion — not buffer the full file in memory | Must | REQ-013 |
| FR-05.17 | CSV fields containing commas, double-quotes, or newlines shall be wrapped in double-quotes with internal quotes doubled (RFC 4180 escaping) | Must | REQ-013 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** a class with 30 students across 15 topics **WHEN** `GET /api/teacher/report` is called **THEN** a CSV file downloads with 31 rows (1 header + 30 data) and 18 columns (name, class, 15 topics, overall avg)
- **GIVEN** a student has never attempted English topics **WHEN** the CSV downloads **THEN** their 5 English topic columns are empty (not "0")
- **GIVEN** a student name containing a comma (e.g. "Kumar, Arun") **WHEN** downloaded **THEN** the name is correctly wrapped in double-quotes in the CSV
- **GIVEN** a teacher with no `classId` **WHEN** requesting the report **THEN** HTTP 404 is returned

---

### 3.x Use Cases

**UC-TEACH-02: Teacher assigns a remedial Math assessment**
1. Teacher sees from heatmap that 8 students scored < 40% in Algebra
2. Teacher clicks "Assign Assessment" → selects Mathematics → enters due date → selects 8 students → clicks Assign
3. System inserts assignment + 8 targets in a transaction
4. System emits `assigned-assessment` to each student's room
5. Those 8 students see a badge appear on their Math subject card

```mermaid
sequenceDiagram
  actor T as Teacher Browser
  participant API as Teacher API
  participant DB as MySQL
  participant IO as Socket.io
  participant S as Student Browsers

  T->>API: POST /teacher/assign { subjectId, studentIds:[...8], dueAt }
  API->>DB: Verify subject exists
  API->>DB: Verify all studentIds in teacher's class
  API->>DB: BEGIN TRANSACTION
  API->>DB: INSERT assignments
  API->>DB: INSERT 8 assignment_targets
  API->>DB: COMMIT
  loop each student
    API->>IO: emit assigned-assessment to student:{id}
    IO->>S: assigned-assessment event
  end
  API-->>T: 201 { assignmentId, targetedStudents: 8 }
```

---

## 4. External Interface Requirements

### 4.1 User Interfaces

```mermaid
flowchart TD
  A[Teacher Dashboard] -->|Click Assign Assessment| B[Assign Modal\nSubject + Students + Due Date]
  B -->|Submit| C{Validation}
  C -->|Valid| D[201 Success\nBadge on student dashboards]
  C -->|Invalid| B
  A -->|Click Download Report| E[Browser file download\nCSV]
```

### 4.3 Software Interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| `POST /api/teacher/assign` | In | HTTPS/JSON | Transactional DB write |
| `GET /api/teacher/report` | In | HTTPS | Streams CSV response |
| MySQL `assignments`, `assignment_targets` | Out | mysql2 | Transactional insert |
| MySQL multi-join for report | Out | mysql2 | Read: users × results × topic_results × topics |
| Socket.io `student:{studentId}` | Out | WSS | `assigned-assessment` event |

---

## 5. Data Requirements

### 5.1 Logical Data Model

```
assignments
  id          CHAR(36) PK
  teacher_id  CHAR(36) FK → users.id
  subject_id  CHAR(36) FK → subjects.id
  note        TEXT NULL
  due_at      DATETIME
  created_at  DATETIME

assignment_targets
  id              CHAR(36) PK
  assignment_id   CHAR(36) FK → assignments.id
  student_id      CHAR(36) FK → users.id
```

### 5.5 Privacy
- Assignment data is visible to the assigning teacher and the targeted student only
- CSV report is downloaded by the teacher; it contains student names and scores — treat as class-level PII

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-05.1 | Performance | Assign endpoint response | < 500 ms for up to 50 student targets |
| NFR-05.2 | Performance | CSV report first byte | < 1 s (streaming starts immediately) |
| NFR-05.3 | Correctness | CSV RFC 4180 compliance | All special characters correctly escaped |
| NFR-05.4 | Security | Cross-class assignment | Zero — SQL check prevents targeting students outside class |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | Response | Message |
|-----------|----------|---------|
| Invalid Zod body | HTTP 400 | Field-level validation details |
| Subject not found | HTTP 404 | `"Subject not found."` |
| Student outside class | HTTP 400 | `"One or more students are not in your class."` |
| No `classId` | HTTP 404 | `"You are not assigned to a class yet."` |
| Socket.io emit failure | Silent catch | Assignment saved; notification not delivered |
| No students in class | CSV with header only | Empty CSV; no error |

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Status |
|--------|-----------|------------|--------|
| FR-05.1–9 | REQ-012, REQ-024 | `teacher/service.ts:assignAssessment` | Built |
| FR-05.10–17 | REQ-013 | `teacher/routes.ts:GET /report` | Built |

---

## 10. Release & Phasing
- **Built (Segments 17):** Both endpoints complete
- **Segment 26 (pending):** Assign modal UI, CSV download button, student notification badge

## 11. Approval & Sign-Off

| Name | Role | Decision | Date |
|------|------|----------|------|
| Vignesh P | Author | Pending | — |

**Revision history:** 2026-06-02 v1.0 — Initial draft
