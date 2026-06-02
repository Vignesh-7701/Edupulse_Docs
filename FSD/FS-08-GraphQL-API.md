# Functional Specification Document
## FS-08 — GraphQL API (schoolBenchmarks · classHeatmap · studentMastery)

| Field | Details |
|-------|---------|
| Document ID | FS-08 |
| Project | EduPulse |
| Version | v1.0 |
| Status | Draft |
| Author | Vignesh P |
| Depends On | FS-01 (Auth), FS-03 (Mastery), FS-04 (Heatmap), FS-06 (Benchmarks), EduPulse CRD v1.0 |
| Last Updated | 2026-06-02 |

---

## 1. Introduction

### 1.1 Purpose
This document specifies the GraphQL API layer for EduPulse, mounted at `POST|GET /graphql`. It provides three queries (one per role) as a flexible alternative to the REST endpoints, allowing clients to request only the fields they need. The GraphiQL interactive playground is enabled in development.

### 1.2 Product / Feature Scope
EduPulse exposes a GraphQL endpoint alongside its REST API. Three queries are defined: `schoolBenchmarks` (manager), `classHeatmap` (teacher), and `studentMastery` (student). All three queries reuse existing service functions from the REST layer; role enforcement is handled inside resolvers via the JWT context.

### 1.3 Intended Audience
- **Backend engineers:** All sections.
- **API consumers / frontend engineers:** Sections 3, 4.3, 7.

### 1.4 Definitions

| Term | Definition |
|------|------------|
| SDL | Schema Definition Language — the string-based GraphQL schema syntax used by `buildSchema()` |
| rootValue | Flat resolver map used with `buildSchema()`; each key maps to a Query field |
| Context | Object passed by `express-graphql` to every resolver; contains `req.user` (JWT payload) |
| GraphiQL | In-browser GraphQL playground with autocomplete and schema docs; enabled in non-production |
| N+1 Problem | Anti-pattern: 1 query for a list + N queries for each item; avoided via batching in benchmarks resolver |

### 1.5 References
- CRD REQ-025 (Could) | Product Spec — no specific section (GraphQL is infrastructure)
- Source: `src/graphql/schema.ts`, `src/graphql/resolvers.ts`, `src/app.ts` (GraphQL mount)
- Reuses: `teacher/service.ts:getHeatmap`, `student/service.ts:getMastery`

### 1.6 Conventions
- **SHALL** = mandatory; `FR-08.N`
- GraphQL always returns HTTP 200; errors appear in the `errors` array of the response

---

## 2. Overall Description

### 2.1 Product Perspective

```mermaid
graph LR
  Client((Browser / API Client)) -->|POST /graphql\n{ query, variables }| MiddlewareAuth[authenticate middleware]
  MiddlewareAuth -->|req.user attached| GraphQL[express-graphql\nschema + rootValue]
  GraphQL -->|context.user.role = manager| BenchResolver[schoolBenchmarks resolver]
  GraphQL -->|context.user.role = teacher| HeatResolver[classHeatmap resolver]
  GraphQL -->|context.user.role = student| MasteryResolver[studentMastery resolver]
  BenchResolver -->|2 SQL queries| MySQL[(MySQL)]
  HeatResolver -->|reuses getHeatmap| Redis[(Redis + MySQL)]
  MasteryResolver -->|reuses getMastery| MySQL
```

### 2.2 Product Functions
- Accept GraphQL queries over `POST /graphql` with JSON body `{ query, variables }`
- Enforce authentication: `authenticate` middleware runs before `graphqlHTTP`
- Enforce role-based access inside each resolver using `context.user.role`
- Return only requested fields (over-fetching prevention)
- Expose GraphiQL playground at `GET /graphql` in development and staging
- Reuse existing REST service functions to avoid logic duplication

### 2.3 Why GraphQL Alongside REST
REST endpoints always return the full data shape regardless of what the client needs (over-fetching). A manager dashboard widget that only needs `schoolName` and `avgScore` currently receives all fields including `weakestTopic`, `studentCount`, etc. GraphQL lets the client request exactly what it needs — useful for lightweight dashboard components and future mobile clients.

---

## 3. Functional Requirements

### 3.1 Feature: GraphQL Endpoint Setup

#### 3.1.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-08.1 | The system shall mount a GraphQL endpoint at `POST /graphql` and `GET /graphql` using `express-graphql` | Must | REQ-025 |
| FR-08.2 | The `authenticate` middleware shall run before `graphqlHTTP` so that `req.user` is populated for all resolvers | Must | REQ-025 |
| FR-08.3 | `req.user` shall be passed to resolvers as `context.user` | Must | REQ-025 |
| FR-08.4 | GraphiQL shall be enabled when `NODE_ENV !== 'production'`; disabled in production | Must | REQ-025 |
| FR-08.5 | The schema shall be defined using `buildSchema()` with SDL string; resolver logic shall be in a separate `resolvers.ts` file | Should | REQ-025 |

#### 3.1.3 Acceptance Criteria
- **GIVEN** a valid JWT **WHEN** `POST /graphql` with a valid query is called **THEN** HTTP 200 is returned with `data` field containing the result
- **GIVEN** no JWT **WHEN** `POST /graphql` is called **THEN** HTTP 401 is returned by `authenticate` middleware (before GraphQL runs)
- **GIVEN** `NODE_ENV=development` **WHEN** `GET /graphql` is visited in a browser **THEN** GraphiQL playground renders

---

### 3.2 Query: schoolBenchmarks (manager role)

#### 3.2.1 Schema
```graphql
type SchoolBenchmark {
  schoolId:     String!
  schoolName:   String!
  avgScore:     Float        # null if no submissions
  studentCount: Int!
  weakestTopic: String       # null if no submissions
}

type Query {
  schoolBenchmarks: [SchoolBenchmark!]!
}
```

#### 3.2.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-08.6 | The `schoolBenchmarks` resolver shall return HTTP-equivalent 401 error if `context.user` is null | Must | REQ-025 |
| FR-08.7 | The resolver shall return an error `"Only managers can access school benchmarks."` if `context.user.role !== 'manager'` | Must | REQ-025 |
| FR-08.8 | The resolver shall return an error if `context.user.programId` is not set | Must | REQ-025 |
| FR-08.9 | The resolver shall return schools in the manager's program ranked by `avgScore` descending; nulls last | Must | REQ-025 |
| FR-08.10 | The weakest topic per school shall be computed using the two-query approach (school avgs + all topic avgs) to avoid N+1 | Must | REQ-025 |
| FR-08.11 | A client requesting only `{ schoolBenchmarks { schoolName avgScore } }` shall receive only those fields (standard GraphQL field selection) | Must | REQ-025 |

#### 3.2.3 Acceptance Criteria
- **GIVEN** a manager JWT **WHEN** `{ schoolBenchmarks { schoolName avgScore weakestTopic } }` is queried **THEN** all schools in the manager's program are returned with correct data
- **GIVEN** a student JWT **WHEN** `schoolBenchmarks` is queried **THEN** `errors: [{ message: "Only managers can access school benchmarks." }]` is returned with HTTP 200

---

### 3.3 Query: classHeatmap (teacher role)

#### 3.3.1 Schema
```graphql
type HeatmapStudent { id: String!; name: String! }
type HeatmapCell    { studentId: String!; avgPct: Float; band: String! }
type HeatmapTopic   { topicId: String!; topicName: String!; cells: [HeatmapCell!]! }
type HeatmapSubject { subjectName: String!; topics: [HeatmapTopic!]! }
type ClassHeatmap   { students: [HeatmapStudent!]!; subjects: [HeatmapSubject!]! }

type Query {
  classHeatmap: ClassHeatmap!
}
```

#### 3.3.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-08.12 | The `classHeatmap` resolver shall return an error if `context.user.role !== 'teacher'` | Must | REQ-025 |
| FR-08.13 | The resolver shall call `getHeatmap(classId)` — the same service function used by `GET /api/teacher/heatmap` — to reuse Redis caching | Must | REQ-025 |
| FR-08.14 | The resolver shall return an error if `context.user.classId` is not set | Must | REQ-025 |

#### 3.3.3 Acceptance Criteria
- **GIVEN** a teacher JWT **WHEN** `{ classHeatmap { students { name } subjects { subjectName } } }` is queried **THEN** the teacher's class heatmap is returned (same data as REST endpoint, from cache if available)
- **GIVEN** a manager JWT **WHEN** `classHeatmap` is queried **THEN** error `"Only teachers can access the class heatmap."` is returned

---

### 3.4 Query: studentMastery (student role)

#### 3.4.1 Schema
```graphql
type MasteryTopic {
  topicId: String!; topicName: String!
  avgPercent: Float; attemptCount: Int!; lastAttempt: String; band: String!
}
type MasterySubject { subjectName: String!; topics: [MasteryTopic!]! }

type Query {
  studentMastery: [MasterySubject!]!
}
```

#### 3.4.2 Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-08.15 | The `studentMastery` resolver shall return an error if `context.user.role !== 'student'` | Must | REQ-025 |
| FR-08.16 | The resolver shall call `getMastery(context.user.userId)` — the same function used by `GET /api/student/mastery` | Must | REQ-025 |
| FR-08.17 | The student shall only be able to query their own mastery; `userId` is taken from JWT context, not from query arguments | Must | REQ-025 |

#### 3.4.3 Acceptance Criteria
- **GIVEN** a student JWT **WHEN** `{ studentMastery { subjectName topics { topicName band } } }` is queried **THEN** the student's own 15-topic mastery map is returned
- **GIVEN** a teacher JWT **WHEN** `studentMastery` is queried **THEN** error `"Only students can access their mastery map."` is returned

---

### 3.x Use Cases

**UC-GQL-01: Manager fetches only school names and avg scores for a custom widget**

```
POST /graphql
Authorization: Bearer <manager_token>

{
  schoolBenchmarks {
    schoolName
    avgScore
  }
}
```
Response: `{ "data": { "schoolBenchmarks": [{ "schoolName": "Greenfield", "avgScore": 72.4 }, ...] } }`

No `weakestTopic`, `studentCount` included → less bandwidth than REST equivalent.

```mermaid
sequenceDiagram
  actor C as Client
  participant Auth as authenticate middleware
  participant GQL as graphqlHTTP
  participant R as Resolver
  participant DB as MySQL

  C->>Auth: POST /graphql { query: "{ schoolBenchmarks { schoolName avgScore } }" }
  Auth->>Auth: jwt.verify → attach req.user
  Auth->>GQL: next()
  GQL->>R: schoolBenchmarks(_, { user: req.user })
  R->>R: Check role === 'manager'
  R->>DB: SELECT school avgs (2 queries)
  R-->>GQL: [{ schoolName, avgScore }]
  GQL-->>C: 200 { "data": { "schoolBenchmarks": [...] } }
```

---

## 4. External Interface Requirements

### 4.3 Software Interfaces

| Interface | Direction | Protocol / format | Notes |
|-----------|-----------|-------------------|-------|
| `POST /graphql` | In | HTTPS / JSON body `{query, variables}` | Requires Bearer token |
| `GET /graphql` | In | HTTPS / Browser | GraphiQL playground (non-production) |
| `getHeatmap(classId)` | Internal | Function call | Reuses Redis cache |
| `getMastery(studentId)` | Internal | Function call | Direct MySQL |
| `schoolBenchmarks` queries | Out | mysql2 | 2 queries: school avgs + topic avgs |

### 4.4 GraphQL Error Response Format
All GraphQL errors return HTTP 200 with:
```json
{
  "data": null,
  "errors": [{ "message": "Only managers can access school benchmarks." }]
}
```
This is different from REST (which uses HTTP status codes). Frontend clients must check `response.errors` as well as `response.data`.

---

## 5. Data Requirements

### 5.1 Data Flow
- GraphQL schema defines the shape; resolvers fetch data from the same MySQL tables and Redis cache used by REST endpoints
- No GraphQL-specific tables; no schema migrations required
- Field selection is handled at the GraphQL layer; underlying queries fetch full data (field projection optimisation is a v2 concern)

### 5.5 Privacy
- Role enforcement is inside resolvers using `context.user`; a student cannot query `schoolBenchmarks` even if they guess the query syntax
- GraphiQL (docs exposure) is disabled in production to prevent schema discovery by unauthorised users

---

## 6. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-08.1 | Performance | `schoolBenchmarks` query response | < 600 ms (same as REST benchmarks) |
| NFR-08.2 | Performance | `classHeatmap` query (cache hit) | < 50 ms |
| NFR-08.3 | Security | GraphiQL in production | Disabled — must return 404 or redirect |
| NFR-08.4 | Correctness | Role enforcement | 100% — no cross-role data access possible |

---

## 7. System Behavior & Error Handling

### 7.2 Error Handling Matrix

| Condition | GraphQL response | HTTP status |
|-----------|------------------|-------------|
| No JWT | HTTP 401 from `authenticate` middleware | 401 (before GraphQL runs) |
| Wrong role | `errors: [{ message: "Only X can access Y." }]` | 200 |
| No programId/classId in JWT | `errors: [{ message: "Account has no X assigned." }]` | 200 |
| Invalid query syntax | `errors: [{ message: "Syntax Error: ..." }]` | 200 |
| Resolver throws (DB error) | `errors: [{ message: error.message }]` | 200 |

### 7.3 Edge Cases
- Client requests a field not in the schema → GraphQL returns a validation error before the resolver runs
- Client sends both REST and GraphQL requests simultaneously → no conflict; they use the same service functions and Redis cache
- `NODE_ENV` not set → defaults to allowing GraphiQL (acceptable only in development; CI/CD should set `NODE_ENV=production` for deployments)

---

## 9. Verification & Traceability

| FSD ID | Source CRD | Design ref | Status |
|--------|-----------|------------|--------|
| FR-08.1–5 | REQ-025 | `app.ts` (GraphQL mount) | Built |
| FR-08.6–11 | REQ-025 | `graphql/resolvers.ts:schoolBenchmarks` | Built |
| FR-08.12–14 | REQ-025 | `graphql/resolvers.ts:classHeatmap` | Built |
| FR-08.15–17 | REQ-025 | `graphql/resolvers.ts:studentMastery` | Built |

---

## 10. Release & Phasing

### 10.1 MVP vs. Later Phases
- **Built (Segment 18):** All three queries + GraphiQL + role enforcement — complete
- **v2:** Add arguments to queries (e.g. `schoolBenchmarks(limit: 5)`); add DataLoader for N+1 protection; add mutations for assignment creation

### 10.2 Rollout
- GraphQL is an additive endpoint; deploying it does not break any existing REST clients
- GraphiQL is gated on `NODE_ENV`; no feature flag needed

---

## 11. Approval & Sign-Off

| Name | Role | Decision | Date | Comments |
|------|------|----------|------|----------|
| Vignesh P | Author | Pending | — | |
| Manager (TBD) | Stakeholder | Pending | — | |

**Revision history:**

| Date | Version | Author | Summary |
|------|---------|--------|---------|
| 2026-06-02 | v1.0 | Vignesh P | Initial draft |

---

## 12. Appendices

### 12.1 Complete GraphQL Schema Reference

```graphql
type SchoolBenchmark {
  schoolId:     String!
  schoolName:   String!
  avgScore:     Float
  studentCount: Int!
  weakestTopic: String
}

type HeatmapStudent { id: String!; name: String! }
type HeatmapCell    { studentId: String!; avgPct: Float; band: String! }
type HeatmapTopic   { topicId: String!; topicName: String!; cells: [HeatmapCell!]! }
type HeatmapSubject { subjectName: String!; topics: [HeatmapTopic!]! }
type ClassHeatmap   { students: [HeatmapStudent!]!; subjects: [HeatmapSubject!]! }

type MasteryTopic {
  topicId: String!; topicName: String!
  avgPercent: Float; attemptCount: Int!; lastAttempt: String; band: String!
}
type MasterySubject { subjectName: String!; topics: [MasteryTopic!]! }

type Query {
  schoolBenchmarks: [SchoolBenchmark!]!
  classHeatmap:     ClassHeatmap!
  studentMastery:   [MasterySubject!]!
}
```

### 12.2 Sample Queries

**Manager — school benchmarks with only name and avg:**
```graphql
{ schoolBenchmarks { schoolName avgScore } }
```

**Teacher — heatmap column headers only (student list):**
```graphql
{ classHeatmap { students { id name } } }
```

**Student — mastery map with band only:**
```graphql
{ studentMastery { subjectName topics { topicName band } } }
```
