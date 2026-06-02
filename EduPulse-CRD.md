# Customer Requirement Document (CRD)

---

## 1. Document Control & Metadata

- **1.1 Document title, version, and status:** EduPulse — Customer Requirement Document | v1.0 | Draft — Pending Manager Review
- **1.2 Author, owner, and key stakeholders:** Vignesh P (Author & Owner); Stakeholders: Students (Grades 6–8), Class Teachers, Program Managers
- **1.3 Revision history:**

| Date | Version | Author | Change summary |
|------|---------|--------|----------------|
| 2026-06-01 | v1.0 | Vignesh P | Initial draft — all sections populated |

- **1.4 Approvals / sign-off matrix:**

| Name | Role | Approval | Date |
|------|------|----------|------|
| Vignesh P | Author / Owner | Pending | — |
| Program Manager TBD | Stakeholder Review | Pending | — |

- **1.5 Related documents:** `02-ProductSpec.md` (Product Requirements), `03-Tech-spec/` (Technical Specification), `Plan.md` (Build Roadmap)

---

## 2. Executive Summary

- **2.1 Purpose of the document:** This CRD defines the concept-level requirements for EduPulse — a real-time student assessment and analytics platform. It establishes the problem being solved, the target users, the goals, the high-level feature set, and the explicit scope boundaries so that downstream product and technical specifications can be written with clarity.

- **2.2 High-level summary of the customer need:** Schools running structured learning programs need a single system where students can take subject-wise assessments and teachers and program managers can see topic-level performance data in real time — not days later. Currently, data collection and data visibility exist as disconnected processes, making timely intervention nearly impossible.

- **2.3 Expected business value / opportunity:** EduPulse enables faster identification of learning gaps at the class and program level, allowing teachers to intervene before a student falls too far behind. Program managers gain live visibility into school performance, reducing reliance on end-of-term reports and enabling mid-program course correction. This improves student outcomes and the measurable effectiveness of learning programs.

- **2.4 Scope summary (one-liner):** A web-based, 3-role (student / teacher / manager) assessment platform for Grades 6–8 covering 3 subjects with real-time dashboards and live Socket.io updates.

---

## 3. Background & Context

- **3.1 Customer / market overview:** The target environment is structured school learning programs, typically serving students in Grades 6–8 across multiple schools managed by a central program organization. Teachers manage classes of 30+ students; program managers oversee multiple schools simultaneously.

- **3.2 Current situation ("as-is" state):** Assessments are administered manually or through basic digital tools that produce static results. Score data is consolidated periodically — often at end of term — into spreadsheets or static reports. Teachers must analyze these reports manually to identify struggling students or weak topic areas. Program managers have no real-time visibility and receive aggregated data only after the fact.

- **3.3 Problem statement / pain points:**
  - Students take assessments but receive no clear, topic-level breakdown of where they are struggling.
  - Teachers can see overall class scores but identifying which specific topic is causing the most trouble for the most students requires manual effort and time.
  - Program managers overseeing multiple schools must wait for end-of-term reports to understand how the program is performing. By that point it is usually too late to course-correct.
  - Assessment data and data visibility are two separate processes that do not connect well.

- **3.4 Business drivers and motivation:** The core driver is program effectiveness: the organization running EduPulse needs to demonstrate measurable improvement in student learning outcomes. Real-time data reduces the feedback loop from weeks to seconds, enabling faster interventions and better results.

- **3.5 Strategic alignment:** EduPulse directly supports the goal of making assessment data immediately actionable rather than historically informative. It aligns with the broader objective of data-driven instruction and evidence-based program management.

---

## 4. Objectives & Success Criteria

- **4.1 Goals and desired outcomes:**
  - Students can take subject-wise assessments and see their topic-level results immediately after submission.
  - Teachers can view a heatmap of learning gaps across their class without any manual calculation.
  - Program managers have a live dashboard showing school-wise performance, participation rates, and program improvement over time.
  - All three roles see updated data in real time — not after a page refresh and not after a day.
  - The system supports 3 subjects (Math, English, Science), 5 topics per subject, and a question bank of 10 questions per topic.

- **4.2 Key metrics / KPIs:**

| KPI | Target |
|-----|--------|
| Assessment result availability after submission | < 5 seconds |
| Teacher heatmap refresh latency | Real-time (Socket.io event-driven) |
| Manager dashboard data freshness | Real-time (Socket.io event-driven) |
| Subjects supported at launch | 3 (Math, English, Science) |
| Topics per subject | 5 |
| Questions per topic in bank | 10 |
| Questions per assessment session | 10 (2 per topic, adaptively selected) |
| Assessment session time limit | 20 minutes |
| Roles supported | 3 (Student, Teacher, Manager) |
| Student participation tracking | Per school, per week |

- **4.3 Definition of success / acceptance at a high level:** The system is considered successful when a student can complete an assessment and see topic-level results instantly; a teacher can view the class heatmap live without manual processing; and a program manager can drill into any school's performance in real time — all within the same platform and within one working deployment cycle.

- **4.4 Non-goals (explicitly out of scope):**
  - No video or audio content — text-based assessments only.
  - No parent-facing portal — only student, teacher, and manager roles.
  - No payment gateway or subscription system.
  - No native mobile app — responsive web app only.
  - No AI-generated question recommendations beyond the adaptive selection algorithm already defined.
  - No live chat or messaging between roles.

---

## 5. Stakeholders & Users

- **5.1 Customer stakeholders and decision-makers:**
  - Program organization (owns the platform, defines learning objectives)
  - School administrators (deploy and manage teacher and student accounts)
  - Program managers (decision-makers for cross-school interventions)

- **5.2 User personas / segments:**

| Persona | Who They Are | Primary Need |
|---------|-------------|--------------|
| Student | School student, Grades 6–8 | Take assessments, see topic-level results, track personal progress |
| Teacher | Class teacher managing 30+ students | Identify class-level gaps, monitor individuals, assign assessments |
| Manager | Program manager overseeing multiple schools | Track school benchmarks, measure program health, monitor participation |

- **5.3 Roles and responsibilities (RACI):**

| Activity | Responsible | Accountable | Consulted | Informed |
|----------|-------------|-------------|-----------|----------|
| Define requirements | Vignesh P | Program Org | Teachers, Managers | Students |
| Build platform | Development Team | Vignesh P | — | Program Org |
| Content (question bank) | Program Org / Teachers | Program Org | Subject Matter Experts | — |
| Deploy and configure schools | Program Org / Admin | Program Org | Teachers | Managers |
| Take assessments | Students | Students | Teachers | Teachers |
| Monitor class performance | Teachers | Teachers | Managers | Program Org |
| Monitor program performance | Managers | Program Org | — | Program Org |

- **5.4 User needs and expectations per persona:**
  - **Student:** Needs a distraction-free assessment interface with a countdown timer, immediate scored results broken down by topic, a personal mastery map showing strengths and weaknesses, and a class leaderboard for motivation.
  - **Teacher:** Needs to see — without manual effort — which topics are weak for which students, get live notifications when students submit, drill into any individual student's history, assign targeted assessments, and download a class performance report.
  - **Manager:** Needs school-level benchmarks, participation rates, program-wide weakest topics, a before-vs-after program effectiveness measure, and a live activity feed showing submissions across all schools.

---

## 6. Scope

- **6.1 In scope:**
  - Web-based platform (responsive, browser-based)
  - Three user roles: Student, Teacher, Manager — each with a distinct dashboard
  - Subject-wise adaptive assessments: Mathematics, English, Science
  - 10-question sessions with 20-minute timer and immediate scored results
  - Topic mastery map and personal progress tracking for students
  - Class leaderboard with real-time rank updates
  - Teacher heatmap (topic × student score grid, color-coded)
  - Live submission feed for teachers and managers via Socket.io
  - Assign assessment feature for teachers
  - CSV export of class results for teachers
  - School benchmarks and participation tracking for managers
  - Program effectiveness (before vs after) comparison for managers
  - School drill-down for managers
  - PDF program report export for managers
  - Authentication: 3 roles, JWT-based with refresh tokens
  - Real-time updates via Socket.io (WebSocket)
  - Deployment on AWS (EC2 + RDS + Redis)

- **6.2 Out of scope:**
  - Parent-facing portal
  - Native mobile app (iOS / Android)
  - Video or audio content in assessments
  - Payment or subscription system
  - AI question generation beyond adaptive selection
  - In-platform messaging or live chat
  - Third-party LMS integrations (e.g., Google Classroom, Moodle)

- **6.3 Assumptions:**
  - All users access the platform via a modern desktop or tablet browser.
  - The question bank is pre-populated by the program organization before launch.
  - Each school has at least one manager-designated administrator who creates teacher and class records.
  - Students are pre-enrolled into classes; self-registration is not required at launch.
  - A stable internet connection is assumed for real-time Socket.io functionality.
  - School data (names, classes, teachers) is seeded during initial deployment.

- **6.4 Dependencies:**
  - MySQL 8.0 (primary data store via AWS RDS)
  - Redis (leaderboard sorted sets, heatmap caching, session management via Upstash)
  - Socket.io (real-time bi-directional event delivery)
  - Node.js / Express + TypeScript (backend runtime)
  - Vanilla HTML/CSS/JS (frontend)
  - AWS EC2 + RDS + Upstash Redis (hosting infrastructure)
  - Nginx + PM2 (reverse proxy and process management)
  - Let's Encrypt / Certbot (SSL)

---

## 7. Customer Requirements

### 7.1 Functional requirements — what the product must do

| ID | Requirement | Feature / Workflow | Priority |
|----|-------------|--------------------|----------|
| REQ-001 | Students must be able to start an assessment for a chosen subject | Assessment — Start | Must |
| REQ-002 | Assessments must present 10 questions (2 per topic) within a 20-minute countdown timer | Assessment — Session | Must |
| REQ-003 | Questions must be selected adaptively based on the student's previous topic-level performance | Assessment — Adaptive Selection | Must |
| REQ-004 | Students must receive an immediate scored results page with topic-wise breakdown after submission | Assessment — Results | Must |
| REQ-005 | Students must be able to view a personal topic mastery map (color-coded per topic) | Student Dashboard — Mastery Map | Must |
| REQ-006 | Students must be able to see a personal progress chart (score trend across last 5 attempts per subject) | Student Dashboard — Progress | Should |
| REQ-007 | Students must be able to see their rank on a class leaderboard that updates in real time | Student Dashboard — Leaderboard | Must |
| REQ-008 | Teachers must be able to view a class overview showing total students, weekly attempt count, and class average | Teacher Dashboard — Overview | Must |
| REQ-009 | Teachers must be able to view a heatmap of topic × student scores, color-coded as red / amber / green | Teacher Dashboard — Heatmap | Must |
| REQ-010 | Teachers must receive a live feed of student submissions via Socket.io without page refresh | Teacher Dashboard — Live Feed | Must |
| REQ-011 | Teachers must be able to drill into any individual student to view their full history and weak topics | Teacher Dashboard — Student Detail | Must |
| REQ-012 | Teachers must be able to assign an assessment (by subject, to specific students or the whole class) | Teacher — Assign Assessment | Should |
| REQ-013 | Teachers must be able to download a topic-wise class performance report as CSV | Teacher — Report Export | Should |
| REQ-014 | Managers must be able to view school-level benchmarks side by side across all schools in their program | Manager Dashboard — Benchmarks | Must |
| REQ-015 | Managers must be able to see a before-vs-after program effectiveness comparison since program start date | Manager Dashboard — Effectiveness | Must |
| REQ-016 | Managers must be able to track participation rates (% of students attempting assessments) per school per week | Manager Dashboard — Participation | Must |
| REQ-017 | Managers must receive a live activity feed of all submissions across all schools | Manager Dashboard — Live Feed | Must |
| REQ-018 | Managers must be able to drill into any school to see its classes and teachers | Manager — School Drill-down | Must |
| REQ-019 | Managers must be able to see the weakest topics ranked program-wide | Manager Dashboard — Weak Topics | Should |
| REQ-020 | Managers must be able to export a full program report as PDF | Manager — Report Export | Could |
| REQ-021 | The system must support 3 roles with separate authenticated sessions: Student, Teacher, Manager | Auth — Role-based Access | Must |
| REQ-022 | Authentication must use JWT with access tokens (15-min expiry) and HTTP-only refresh tokens | Auth — JWT | Must |
| REQ-023 | The assessment timer must auto-submit the session when it reaches zero | Assessment — Auto-submit | Must |
| REQ-024 | Students assigned an assessment by a teacher must receive a real-time notification | Assessment — Assignment Notification | Should |
| REQ-025 | The GraphQL endpoint must allow querying school benchmarks, class heatmap, and student mastery | API — GraphQL | Could |

- **7.1.1 Grouped by feature / workflow:** Requirements are grouped as: Assessment (REQ-001 to REQ-004, REQ-023), Student Dashboard (REQ-005 to REQ-007), Teacher Dashboard (REQ-008 to REQ-013, REQ-024), Manager Dashboard (REQ-014 to REQ-020), Authentication (REQ-021 to REQ-022), API (REQ-025).
- **7.1.2 Unique requirement IDs for traceability:** REQ-001 through REQ-025 as listed above.
- **7.1.3 Priority (MoSCoW):** Must = core MVP; Should = important but deferrable one sprint; Could = nice-to-have; Won't = explicitly excluded (see Non-Goals).

### 7.2 Non-functional requirements

- **Performance:** Assessment results must be visible to the submitting student within 5 seconds of submission. Teacher heatmap and manager dashboards must reflect a new submission within the same Socket.io event cycle (sub-second for connected clients).
- **Scalability:** The system must support a minimum of 500 concurrent students across multiple schools. Redis caching (30-second TTL on the heatmap) is required to protect the database under load.
- **Availability:** The platform must target 99.5% uptime during school hours (07:00–18:00 local time). PM2 on AWS EC2 provides process-level restart on crash.
- **Security:** All routes except `/auth/login` and `/auth/register` must require a valid JWT. Data-level access control must scope all queries to the authenticated user's class or program (teachers cannot access other classes; managers cannot access other programs). Login must be rate-limited (max 10 attempts per 15 minutes). Helmet HTTP security headers and CORS origin restriction are required.
- **Usability:** The assessment interface must present one question at a time with a visible countdown timer. The heatmap must use a clear color scale (red / amber / green) legible without color-blind accommodation (first version).
- **Accessibility:** The platform must be usable on desktop and tablet browsers (Chrome, Firefox, Safari — current versions). No native mobile app is required.
- **Compliance:** No payment data is stored. Student PII is limited to name, email, class, and role. Data retention policy to be defined by the program organization.

### 7.3 Data requirements

| Entity | Key Fields | Notes |
|--------|-----------|-------|
| User | id, name, email, password (bcrypt), role, class_id / school_id / program_id | Roles: student, teacher, manager |
| Class | id, name, school_id, teacher_id | Each class belongs to one school |
| School | id, name, program_id | Each school belongs to one program |
| Subject | id, name | Math, English, Science |
| Topic | id, name, subject_id | 5 per subject |
| Question | id, topic_id, question_text, options (JSON), correct_answer | 10 per topic |
| Assessment Result | id, student_id, subject_id, total_score, submitted_at | One row per session |
| Topic Result | id, result_id, topic_id, score | One row per topic per session |
| Assignment | id, teacher_id, subject_id, due_date, class_id | Created by teacher |
| Assignment Target | id, assignment_id, student_id | Specific student targets |

- **Inputs:** Student answers submitted as a JSON array per assessment session.
- **Outputs:** Scored results with per-topic breakdowns; CSV and PDF reports; leaderboard data from Redis sorted set.
- **Retention:** Assessment history retained indefinitely for trend analysis. Policy for deletion TBD with program organization.
- **Privacy:** Student data must not be accessible across schools or programs. Passwords stored as bcrypt hashes only.

### 7.4 Integration requirements

| Integration | Purpose | Direction |
|-------------|---------|-----------|
| MySQL 8.0 (AWS RDS) | Primary persistent data store | Read / Write |
| Redis (Upstash) | Leaderboard (sorted set), heatmap cache, session TTL | Read / Write |
| Socket.io | Real-time event delivery to teacher and manager dashboards, student leaderboard | Bi-directional |
| GraphQL endpoint (`/graphql`) | Flexible querying of benchmarks, heatmap, mastery data | Read |
| AWS EC2 | Application hosting | Infrastructure |
| Nginx | Reverse proxy, SSL termination | Infrastructure |
| PM2 | Process management and crash recovery | Infrastructure |
| Let's Encrypt / Certbot | Free SSL certificate for HTTPS | Infrastructure |

- No third-party LMS or SIS integrations are in scope for this version.

### 7.5 Regulatory / compliance requirements

- No payment data is processed; PCI-DSS compliance is not applicable.
- Student age (Grades 6–8, approximately 11–14 years) may trigger COPPA or equivalent local child data protection obligations depending on jurisdiction — the program organization is responsible for compliance verification.
- HTTPS is mandatory for all production traffic (Let's Encrypt SSL).
- Passwords must be stored as bcrypt hashes; plaintext storage is prohibited.
- Role-based data isolation must be enforced at the SQL query level (not only middleware).

---

## 8. Use Cases & User Scenarios

- **8.1 Key use cases / user stories:**

| ID | User Story |
|----|-----------|
| UC-001 | As a student, I want to start a Math assessment so I can practice and see where I am weak. |
| UC-002 | As a student, I want to see my topic-level results immediately after submitting so I know exactly which topics to focus on. |
| UC-003 | As a student, I want to see my rank on the class leaderboard update live so I stay motivated. |
| UC-004 | As a teacher, I want to view the class heatmap so I can identify which topics need the most attention without manually crunching numbers. |
| UC-005 | As a teacher, I want to see a live feed of student submissions so I know who has completed the assessment and who hasn't. |
| UC-006 | As a teacher, I want to assign an assessment to specific students so I can target remediation. |
| UC-007 | As a teacher, I want to download a CSV of class results so I can share it with the school admin. |
| UC-008 | As a manager, I want to see school-by-school benchmark scores so I can identify which schools need support. |
| UC-009 | As a manager, I want to see participation rates per school so I know which schools are not engaging students. |
| UC-010 | As a manager, I want to compare average scores before and after program start so I can demonstrate program effectiveness to stakeholders. |

- **8.2 Workflow / journey descriptions:**

  **Student Assessment Flow:**
  1. Student logs in → lands on Student Dashboard showing subject cards with last score.
  2. Clicks "Start Assessment" on a subject → system selects 10 questions adaptively.
  3. Student answers one question at a time; countdown timer runs from 20:00.
  4. On final question submit (or timer expiry) → `POST /api/assessments/submit`.
  5. Results page shows total score and topic-wise breakdown instantly.
  6. Leaderboard rank updates in real time via Socket.io.
  7. Teacher's live feed receives a `new-submission` event.

  **Teacher Heatmap Flow:**
  1. Teacher logs in → lands on Teacher Dashboard showing class stats.
  2. Navigates to Heatmap page → `GET /api/teacher/heatmap` (cached in Redis, 30s TTL).
  3. Heatmap renders as a topic × student grid with red/amber/green cells.
  4. Live feed panel updates automatically when students submit.
  5. Teacher clicks a student name → individual student view with full mastery history.

  **Manager Benchmarks Flow:**
  1. Manager logs in → lands on Manager Dashboard with program stat cards.
  2. Navigates to Benchmarks page → school comparison table, sortable by column.
  3. Manager clicks a school → `GET /api/manager/schools/:id` → class and teacher breakdown.
  4. Live activity feed shows all submissions across all schools in real time.

- **8.3 Acceptance criteria per use case:**

| Use Case | Acceptance Criteria |
|----------|-------------------|
| UC-001 | Assessment starts within 3 seconds of clicking Start; 10 questions presented one at a time; timer visible and counting down. |
| UC-002 | Results page visible within 5 seconds of submission; topic-wise scores shown; each question shows student answer vs correct answer. |
| UC-003 | Leaderboard rank visible on dashboard; rank updates without page refresh when a classmate submits. |
| UC-004 | Heatmap renders within 3 seconds; all class students and all 5 topics for the selected subject shown; color coding matches score bands. |
| UC-005 | New entry appears in live feed within 2 seconds of a student submitting; no page refresh required. |
| UC-006 | Teacher selects subject and due date; targeted students receive a notification badge; assignment is recorded in the database. |
| UC-007 | CSV file downloads on click; contains one row per student with all topic scores and overall average. |
| UC-008 | All schools in the manager's program visible in the table; sorted by average score by default; clicking a column header re-sorts. |
| UC-009 | Participation rate (%) shown per school; defined as students who attempted at least one assessment in the selected week. |
| UC-010 | Two averages displayed per school: before program start date and after; percentage change shown. |

- **8.4 Edge cases and exceptions:**
  - Student closes the browser mid-assessment: timer continues server-side; on reconnect, remaining time and submitted answers are restored from session state.
  - Student's internet drops during assessment: last submitted answers are preserved; student can resume if session has not expired.
  - Teacher heatmap with zero submissions: cells display as grey / no-data state rather than red.
  - Manager with no schools in program: dashboard shows empty state with guidance message.
  - Assessment auto-submit on timer expiry: all answered questions are submitted; unanswered questions score zero.
  - Duplicate submission attempt (double-click): server must be idempotent — second submission within same session is rejected with a 409 response.

---

## 9. Constraints & Risks

- **9.1 Technical, business, legal, and budgetary constraints:**
  - Platform must remain within AWS Free Tier limits for initial deployment (EC2 t2.micro, RDS db.t3.micro, Upstash Redis free tier).
  - No budget for commercial LMS integrations or third-party question bank licensing in this phase.
  - Frontend must be built in vanilla HTML/CSS/JS (no heavy SPA framework) to keep the build simple and portable.
  - TypeScript must be used for the backend to satisfy the project's learning objectives.

- **9.2 Timeline constraints:**
  - The project is structured as a sequential 28-segment build plan (see `Plan.md`). Each segment is estimated at 1–5 hours. Full build through deployment is estimated at approximately 90–100 hours of active development time.
  - No external deadline has been set; timeline is self-paced per the build plan.

- **9.3 Known risks and mitigation considerations:**

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| AWS Free Tier limits exceeded under load testing | Service disruption / unexpected cost | Medium | Set billing alerts; cap concurrent users in testing; use Upstash free tier instead of ElastiCache |
| Socket.io scalability issue if scaled to multiple EC2 instances | Real-time updates broken across nodes | Low (single-node initially) | Use Redis adapter for Socket.io when horizontal scaling is needed |
| Student data privacy non-compliance (child data regulations) | Legal risk for program organization | Medium | Program org must verify jurisdiction-specific compliance; platform provides bcrypt hashing and role isolation |
| Adaptive question bank depletion (only 10 questions per topic) | Repetitive questions reduce assessment validity | Medium | Acceptable for v1; plan for question bank expansion in a future phase |
| Browser timer inaccuracy (setInterval drift) | Assessment timer could be slightly off | Low | Timer is display-only; server-side submission timestamp is authoritative |
| MySQL query performance under high concurrency | Slow heatmap / dashboard loads | Medium | Redis caching (30s TTL) on the heatmap; connection pooling on MySQL; indexed foreign keys |

- **9.4 Open issues / questions to resolve:**

| # | Question | Owner | Target Resolution |
|---|----------|-------|-------------------|
| 1 | What is the maximum class size per teacher? (Affects heatmap query complexity) | Program Org | Before product spec finalization |
| 2 | Should student data be exportable in a GDPR-compliant format? | Program Org / Legal | Before deployment |
| 3 | Will the question bank be editable by teachers via the UI, or only by admins via database seeding? | Program Org | Before Segment 5 |
| 4 | Should the manager PDF report be generated server-side or client-side? | Engineering | Before Segment 19 |
| 5 | Is a custom domain required at deployment, or is the EC2 Elastic IP sufficient for the initial release? | Program Org | Before Segment 28 |

---

## 10. Requirement Prioritization & Phasing

- **10.1 Prioritized requirement list:**

| Priority Band | Requirements |
|--------------|-------------|
| Must (MVP) | REQ-001, REQ-002, REQ-003, REQ-004, REQ-005, REQ-007, REQ-008, REQ-009, REQ-010, REQ-011, REQ-014, REQ-015, REQ-016, REQ-017, REQ-018, REQ-021, REQ-022, REQ-023 |
| Should (v1.1) | REQ-006, REQ-012, REQ-013, REQ-019, REQ-024 |
| Could (v2) | REQ-020, REQ-025 |

- **10.2 Release phasing / MVP vs. future phases:**

| Phase | Description | Key Deliverables |
|-------|------------|-----------------|
| MVP (Segments 1–23) | Full backend + API + real-time layer | All Must requirements; auth; assessment flow; teacher and manager APIs; Socket.io; Docker; Swagger |
| v1.0 Frontend (Segments 24–27) | Vanilla JS frontend for all 3 roles | Student dashboard + assessment flow; teacher dashboard + heatmap + live feed; manager benchmarks + drill-down |
| v1.0 Deployment (Segment 28) | AWS production deployment | EC2 + RDS + Upstash; Nginx + PM2; HTTPS; live public URL |
| v1.1 | Should-priority enhancements | Assignment notifications; CSV export; progress charts; participation detail |
| v2 | Could-priority features | Manager PDF export; GraphQL endpoint; question bank management UI |

- **10.3 Trade-off considerations:**
  - Vanilla JS frontend was chosen over a React SPA to reduce build complexity and focus learning value on the backend. This trades off maintainability at scale for simplicity in the initial build.
  - A single-server AWS deployment (one EC2 instance) is chosen for cost. This limits horizontal scalability but is appropriate for the program scale at launch.
  - Redis heatmap caching (30s TTL) trades perfect real-time accuracy for database protection under concurrent teacher loads.

---

## 11. Acceptance & Validation

- **11.1 Acceptance criteria (overall):**
  - All Must-priority requirements (REQ-001 through REQ-023, excluding Should/Could) pass functional testing.
  - Role isolation verified: student cannot access teacher or manager routes; teacher cannot access another teacher's class data; manager cannot access another program's data.
  - Real-time updates confirmed: Socket.io events visible in teacher/manager dashboards and student leaderboard without page refresh.
  - `docker compose up --build` starts the full stack (app + MySQL + Redis) and all health checks pass.
  - `https://<production-url>/health` returns 200 OK.
  - `https://<production-url>/api-docs` renders Swagger UI with all documented endpoints.

- **11.2 Validation / testing expectations:**
  - Unit tests: Jest + ts-jest covering the scoring algorithm and adaptive question selection logic. Target 80%+ coverage on core logic files.
  - Integration tests: Supertest covering auth endpoints (`register`, `login`, protected route rejection).
  - Manual testing: Each role's complete user journey executed in a real browser against the deployed environment.
  - Performance: Heatmap endpoint load tested with 10 simultaneous teacher requests; response time must remain < 3 seconds with Redis cache active.

- **11.3 Sign-off criteria:**
  - All Must-priority acceptance criteria verified and documented.
  - No P1 (blocker) bugs outstanding at sign-off.
  - Author (Vignesh P) completes a walkthrough demo covering all three role dashboards.
  - Manager stakeholder reviews and approves the document.

---

## 12. Appendices

- **12.1 Glossary / definitions and acronyms:**

| Term | Definition |
|------|-----------|
| CRD | Customer / Concept Requirements Document — this document |
| PRD | Product Requirements Document — detailed feature spec (`02-ProductSpec.md`) |
| Heatmap | A topic × student grid where each cell is color-coded red/amber/green by score |
| Mastery Map | A student-facing color-coded grid showing strength and weakness per topic |
| Adaptive Selection | Choosing assessment questions based on the student's prior performance on that topic |
| Socket.io | A JavaScript library enabling real-time bi-directional event communication over WebSocket |
| JWT | JSON Web Token — a signed token used for stateless authentication |
| Redis | An in-memory data store used for caching and the leaderboard sorted set |
| MoSCoW | Prioritization method: Must, Should, Could, Won't |
| TTL | Time to Live — how long a cached value is valid before expiry |
| EC2 | Amazon Elastic Compute Cloud — virtual server hosting |
| RDS | Amazon Relational Database Service — managed MySQL hosting |
| PM2 | Node.js process manager for production deployments |

- **12.2 Reference materials and research:**
  - `Plan.md` — EduPulse 28-segment build roadmap (source of technical and feature scope)
  - `02-ProductSpec.md` — detailed product feature specification
  - `03-Tech-spec/` — technical architecture and database schema

- **12.3 Mockups, wireframes, or diagrams:**
  - Frontend wireframes to be produced in `03-Tech-spec/` prior to Segment 24.
  - Database schema ERD to be documented in `03-Tech-spec/` prior to Segment 1.

- **12.4 Traceability matrix (requirement → source → priority):**

| Requirement ID | Source | Priority | Linked Use Case |
|----------------|--------|----------|-----------------|
| REQ-001 | CRD §3 Problem Statement + §6.1 Student Features | Must | UC-001 |
| REQ-002 | CRD §6.1 Student Features — Assessment session definition | Must | UC-001 |
| REQ-003 | CRD §6.1 Student Features — Adaptive question selection | Must | UC-001 |
| REQ-004 | CRD §3 Problem Statement + §6.1 Student Features | Must | UC-002 |
| REQ-005 | CRD §6.1 Student Features — Topic mastery map | Must | UC-002 |
| REQ-006 | CRD §6.1 Student Features — Personal progress chart | Should | UC-002 |
| REQ-007 | CRD §6.1 Student Features — Class leaderboard | Must | UC-003 |
| REQ-008 | CRD §6.2 Teacher Features — Class overview | Must | UC-004 |
| REQ-009 | CRD §6.2 Teacher Features — Learning gap heatmap | Must | UC-004 |
| REQ-010 | CRD §6.2 Teacher Features — Live submission feed | Must | UC-005 |
| REQ-011 | CRD §6.2 Teacher Features — Individual student drill-down | Must | UC-005 |
| REQ-012 | CRD §6.2 Teacher Features — Assign assessment | Should | UC-006 |
| REQ-013 | CRD §6.2 Teacher Features — Download class report | Should | UC-007 |
| REQ-014 | CRD §6.3 Manager Features — School benchmarks | Must | UC-008 |
| REQ-015 | CRD §6.3 Manager Features — Program effectiveness | Must | UC-010 |
| REQ-016 | CRD §6.3 Manager Features — Participation tracking | Must | UC-009 |
| REQ-017 | CRD §6.3 Manager Features — Live activity feed | Must | UC-008 |
| REQ-018 | CRD §6.3 Manager Features — School drill-down | Must | UC-008 |
| REQ-019 | CRD §6.3 Manager Features — Weakest topics | Should | UC-008 |
| REQ-020 | CRD §6.3 Manager Features — Export program report | Could | — |
| REQ-021 | CRD §5.2 User Personas — 3-role system | Must | All |
| REQ-022 | Plan.md Segment 3 — Authentication design | Must | All |
| REQ-023 | CRD §6.1 Student Features — 20-minute timer | Must | UC-001 |
| REQ-024 | CRD §6.2 Teacher Features — Assign assessment | Should | UC-006 |
| REQ-025 | Plan.md Segment 18 — GraphQL setup | Could | UC-008 |
