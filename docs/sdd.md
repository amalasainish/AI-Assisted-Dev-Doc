# Software Design Document (SDD): LivePulse

**Version:** 1.0 (MVP)  
**Source PRD:** [prd.md](file:///d:/BuildWithLaz/AI-Assisted%20Dev%20Doc/docs/prd.md)  
**Purpose:** Architectural guardrail and implementation specification for developers and AI coding agents.

---

## 1. Architecture Overview

### Chosen Style: Modular Monolith with Vertical Slice Organization
LivePulse will be built as a **single deployable ASP.NET Core Modular Monolith** (.NET 9 / C# 13) organized by **feature/domain modules** (`Sessions`, `Questions`, `Polls`, `Realtime`), where each module encapsulates its own endpoints, request/response DTOs, validators, and data access.

### Why This Fits the MVP Requirements
- **Zero distributed-system overhead:** A single process hosts the REST API, SignalR Hub, EF Core persistence, and static frontend assets—matching the PRD constraint of a single modular monolith.
- **High cohesion, low coupling:** Grouping by domain module (rather than horizontal `Controllers/` + `Services/` + `Repositories/` mega-folders) keeps changes localized and prevents AI agents from tangling unrelated features.
- **Easy evolution:** If traffic later requires scaling out, modules already have clear boundaries, and SignalR can adopt a Redis backplane without rewriting domain logic.

### Key Architectural Decisions & Trade-offs
| Decision | Choice for MVP | Trade-off / Rationale |
| :--- | :--- | :--- |
| **Mutation vs. Push Transport** | **HTTP REST** for all writes/reads; **SignalR** for server-to-client real-time broadcasts (plus `JoinSessionGroup`). | REST makes validation, auth headers, status codes, OpenAPI docs, and integration testing straightforward; SignalR focuses solely on low-latency push. |
| **Database** | **PostgreSQL 16+** via EF Core + Npgsql. | Strong transactional integrity, native `UNIQUE` constraints for duplicate-vote prevention, and reliable concurrency handling. |
| **Caching / Backplane** | **No Redis in MVP** (single-instance in-memory SignalR + ASP.NET Core rate limiter). | Avoids extra infrastructure for MVP (<200 concurrent users/session). Trade-off: single-instance only; horizontal scaling later requires adding `Microsoft.AspNetCore.SignalR.StackExchangeRedis`. |
| **Client Identity** | Server-issued opaque tokens (`HostToken`, `ParticipantToken`) stored client-side and sent via headers. | Meets zero-login requirement. Trade-off: clearing browser storage resets participant identity. |
| **Open PRD Defaults** | Live poll results visible immediately; poll votes are final; opening a poll fails (`409`) if another poll is already `Open`; question ties broken by `CreatedAtUtc ASC`. | Eliminates ambiguity for implementation; each rule can be toggled in one place later if needed. |

---

## 2. Technology Stack & Dependencies

| Layer | Technology / Package | Purpose |
| :--- | :--- | :--- |
| **Runtime & Framework** | `.NET 9` (`net9.0`), ASP.NET Core Minimal APIs | High-performance HTTP endpoints, DI, middleware, and static file hosting. |
| **Real-Time** | `Microsoft.AspNetCore.SignalR` (built-in) | WebSocket/SSE/Long-Polling real-time push to session groups. |
| **Database & ORM** | `PostgreSQL 16+`, `Npgsql.EntityFrameworkCore.PostgreSQL`, `Microsoft.EntityFrameworkCore.Design` | Relational persistence, migrations, unique constraints, and atomic updates. |
| **Validation** | `FluentValidation.DependencyInjectionExtensions` | Declarative request DTO validation with consistent `400` error mapping. |
| **API Documentation** | `Microsoft.AspNetCore.OpenApi`, `Scalar.AspNetCore` (Dev only) | Machine-readable OpenAPI spec and interactive testing UI. |
| **Rate Limiting** | `Microsoft.AspNetCore.RateLimiting` (built-in) | Per-IP / per-token fixed-window rate limiting on write endpoints. |
| **Observability** | `Serilog.AspNetCore` (or built-in structured `ILogger`) + ASP.NET Core Health Checks (`AspNet.HealthChecks.NpgSql`) | Structured JSON logs and `/health` readiness/liveness checks. |
| **Testing** | `xUnit`, `Microsoft.AspNetCore.Mvc.Testing`, `Testcontainers.PostgreSql`, `FluentAssertions`, `Microsoft.AspNetCore.SignalR.Client` | Unit tests, real-Postgres API integration tests, and SignalR end-to-end tests. |
| **Frontend (Simple SPA)** | React 19 + TypeScript + Vite + `@microsoft/signalr` (built to `wwwroot/` or separate dev server) | Mobile-first UI for Host and Participant views. |

---

## 3. Project & Folder Structure

```text
LivePulse/
├── docs/
│   ├── prd.md
│   └── sdd.md
├── src/
│   ├── LivePulse.Api/                      # Single deployable ASP.NET Core host
│   │   ├── Program.cs                      # DI registration, middleware, endpoint mapping
│   │   ├── appsettings.json
│   │   ├── Common/
│   │   │   ├── Auth/                       # HostToken & ParticipantToken extraction/validation
│   │   │   ├── Errors/                     # Global ExceptionHandler -> ProblemDetails
│   │   │   ├── Validation/                 # Endpoint filter for FluentValidation
│   │   │   └── CodeGeneration/             # 6-char join code & cryptographic token generator
│   │   ├── Persistence/
│   │   │   ├── LivePulseDbContext.cs
│   │   │   ├── Configurations/             # IEntityTypeConfiguration<T> per entity
│   │   │   └── Migrations/                 # EF Core migrations
│   │   ├── Modules/
│   │   │   ├── Sessions/                   # Create session, join session, get state, end session
│   │   │   │   ├── Session.cs
│   │   │   │   ├── ParticipantSession.cs
│   │   │   │   ├── SessionEndpoints.cs
│   │   │   │   └── Contracts/
│   │   │   ├── Questions/                  # Submit, list, toggle upvote, answer, hide/delete
│   │   │   │   ├── Question.cs
│   │   │   │   ├── QuestionUpvote.cs
│   │   │   │   ├── QuestionEndpoints.cs
│   │   │   │   └── Contracts/
│   │   │   ├── Polls/                      # Create, open, close, vote, results
│   │   │   │   ├── Poll.cs
│   │   │   │   ├── PollOption.cs
│   │   │   │   ├── PollVote.cs
│   │   │   │   ├── PollEndpoints.cs
│   │   │   │   └── Contracts/
│   │   │   └── Realtime/                   # SignalR Hub + strongly-typed broadcast service
│   │   │       ├── LivePulseHub.cs
│   │   │       ├── ILivePulseClient.cs
│   │   │       └── SessionBroadcaster.cs
│   │   └── wwwroot/                        # Built frontend static assets (production)
│   └── frontend/                           # React + TypeScript + Vite source
└── tests/
    ├── LivePulse.UnitTests/                # Domain rules, code generator, validators
    └── LivePulse.IntegrationTests/         # WebApplicationFactory + Testcontainers.PostgreSql + SignalR
```

### Module Boundary Rules
- **No cross-module entity mutations outside DbContext:** Modules share `LivePulseDbContext` for transactional queries/writes, but business rules for `Session` (e.g., active check), `Question`, and `Poll` live inside their respective module handlers.
- **Realtime is push-only:** `Modules/Realtime` never writes to the database; other modules inject `ISessionBroadcaster` to emit events *after* database transactions commit.
- **No `Controllers/` folder:** Use Minimal API route groups (`MapGroup("/api/v1/...")`) with dedicated endpoint classes.

---

## 4. Data Model & Database Design

### Entity-Relationship Diagram

```mermaid
erDiagram
    SESSION ||--o{ PARTICIPANT_SESSION : has
    SESSION ||--o{ QUESTION : contains
    SESSION ||--o{ POLL : contains
    PARTICIPANT_SESSION ||--o{ QUESTION : submits
    PARTICIPANT_SESSION ||--o{ QUESTION_UPVOTE : casts
    QUESTION ||--o{ QUESTION_UPVOTE : receives
    POLL ||--|{ POLL_OPTION : has
    POLL ||--o{ POLL_VOTE : receives
    POLL_OPTION ||--o{ POLL_VOTE : receives
    PARTICIPANT_SESSION ||--o{ POLL_VOTE : casts

    SESSION {
        uuid id PK
        varchar(6) join_code
        varchar(120) title
        varchar(64) host_token_hash
        varchar(16) status
        timestamptz created_at_utc
        timestamptz ended_at_utc
    }
    PARTICIPANT_SESSION {
        uuid id PK
        uuid session_id FK
        varchar(64) token_hash
        varchar(40) display_name
        timestamptz created_at_utc
    }
    QUESTION {
        uuid id PK
        uuid session_id FK
        uuid participant_session_id FK
        varchar(40) author_name
        varchar(500) body
        int upvote_count
        boolean is_answered
        boolean is_hidden
        timestamptz created_at_utc
    }
    QUESTION_UPVOTE {
        uuid id PK
        uuid question_id FK
        uuid participant_session_id FK
        timestamptz created_at_utc
    }
    POLL {
        uuid id PK
        uuid session_id FK
        varchar(200) prompt
        varchar(16) status
        timestamptz created_at_utc
        timestamptz opened_at_utc
        timestamptz closed_at_utc
    }
    POLL_OPTION {
        uuid id PK
        uuid poll_id FK
        varchar(100) text
        int sort_order
        int vote_count
    }
    POLL_VOTE {
        uuid id PK
        uuid poll_id FK
        uuid poll_option_id FK
        uuid participant_session_id FK
        timestamptz created_at_utc
    }
```

### Key Tables, Constraints & Indexes
1. **`sessions`**
   - `status`: `'Active' | 'Ended'`.
   - `host_token_hash`: SHA-256 hex hash of the 32-byte URL-safe Host Token (never store raw token).
   - **Partial Unique Index:** `UNIQUE (join_code) WHERE status = 'Active'` — guarantees active join code uniqueness while allowing old ended codes to be recycled eventually.
2. **`participant_sessions`**
   - `token_hash`: SHA-256 hex hash of the Participant Session Token.
   - **Unique Index:** `UNIQUE (session_id, token_hash)`.
3. **`questions`**
   - `upvote_count`: Denormalized integer counter updated atomically inside the same DB transaction as `question_upvotes` insert/delete.
   - `is_hidden`: Soft-hide flag for moderation (`Delete` can either hard-delete or set `is_deleted`/`is_hidden`—MVP uses `is_hidden = true` for Hide and hard `DELETE` for Delete).
   - **Index:** `(session_id, is_hidden, is_answered, upvote_count DESC, created_at_utc ASC)` for fast feed queries.
4. **`question_upvotes`**
   - **Unique Constraint:** `UNIQUE (question_id, participant_session_id)` — database-level guarantee against duplicate upvotes under concurrent requests.
5. **`polls`**
   - `status`: `'Draft' | 'Open' | 'Closed'`.
   - **Partial Unique Index:** `UNIQUE (session_id) WHERE status = 'Open'` — enforces the "at most one Open poll per session" rule at the database level.
6. **`poll_options`**
   - `vote_count`: Denormalized counter updated atomically on vote insert.
   - **Unique Constraint:** `UNIQUE (poll_id, sort_order)`.
7. **`poll_votes`**
   - **Unique Constraint:** `UNIQUE (poll_id, participant_session_id)` — database-level guarantee against duplicate poll votes under concurrent requests.

---

## 5. API Design & Contracts

### Conventions
- **Base Path:** `/api/v1` (URL path versioning).
- **Content-Type:** `application/json` (UTF-8).
- **Error Format:** RFC 9457 `ProblemDetails` (`application/problem+json`) with `type`, `title`, `status`, `detail`, `traceId`, and `errors` (for validation failures).

### REST Endpoints

#### Sessions
| Method | Path | Auth | Request Body | Response (`2xx`) |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/sessions` | Public | `{ "title": "string" }` | `201` `{ "sessionId", "joinCode", "title", "status", "hostToken", "createdAtUtc" }` |
| `POST` | `/api/v1/sessions/join` | Public | `{ "joinCode": "LAZ429", "displayName": "string?" }` | `200` `{ "sessionId", "joinCode", "title", "status", "participantToken", "displayName" }` |
| `GET` | `/api/v1/sessions/{joinCode}/state` | Participant or Host Token | — | `200` Full snapshot: `{ session, questions[], activePoll, closedPolls[], myUpvotedQuestionIds[], myVotedPollOptionIds }` |
| `POST` | `/api/v1/sessions/{sessionId}/end` | Host Token | — | `200` `{ "sessionId", "status": "Ended", "endedAtUtc" }` |

#### Questions (Q&A)
| Method | Path | Auth | Request Body | Response (`2xx`) |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/sessions/{sessionId}/questions` | Participant or Host Token | `{ "body": "string" }` | `201` `{ "id", "authorName", "body", "upvoteCount": 0, "isAnswered": false, "createdAtUtc" }` |
| `POST` | `/api/v1/sessions/{sessionId}/questions/{questionId}/upvote` | Participant Token | — (toggles upvote on/off) | `200` `{ "questionId", "upvoteCount", "hasUpvoted": true \| false }` |
| `PATCH` | `/api/v1/sessions/{sessionId}/questions/{questionId}/answer` | Host Token | `{ "isAnswered": true \| false }` | `200` `{ "questionId", "isAnswered" }` |
| `PATCH` | `/api/v1/sessions/{sessionId}/questions/{questionId}/hide` | Host Token | — | `204 No Content` |
| `DELETE` | `/api/v1/sessions/{sessionId}/questions/{questionId}` | Host Token | — | `204 No Content` |

#### Polls
| Method | Path | Auth | Request Body | Response (`2xx`) |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/sessions/{sessionId}/polls` | Host Token | `{ "prompt": "string", "options": ["A", "B"], "openImmediately": true }` | `201` `{ "id", "prompt", "status", "options": [{ "id", "text", "voteCount", "percentage" }] }` |
| `POST` | `/api/v1/sessions/{sessionId}/polls/{pollId}/open` | Host Token | — | `200` Poll DTO (`status: "Open"`) |
| `POST` | `/api/v1/sessions/{sessionId}/polls/{pollId}/close` | Host Token | — | `200` Poll DTO (`status: "Closed"`) |
| `POST` | `/api/v1/sessions/{sessionId}/polls/{pollId}/vote` | Participant Token | `{ "optionId": "uuid" }` | `200` `{ "pollId", "selectedOptionId", "totalVotes", "options": [...] }` |

### SignalR Hub Contract (`/hubs/livepulse`)
- **Client → Server:**
  - `JoinSession(string joinCode)` — Validates session exists and adds connection to SignalR group `session:{sessionId}`.
  - `LeaveSession(string joinCode)` — Removes connection from group.
- **Server → Client (`ILivePulseClient`):**
  - `QuestionCreated(QuestionDto question)`
  - `QuestionUpvoteUpdated(Guid questionId, int upvoteCount)`
  - `QuestionAnsweredUpdated(Guid questionId, bool isAnswered)`
  - `QuestionRemoved(Guid questionId)` (emitted for both Hide and Delete)
  - `PollOpened(PollDto poll)`
  - `PollVoteUpdated(Guid pollId, int totalVotes, IReadOnlyList<PollOptionResultDto> options)`
  - `PollClosed(PollDto poll)`
  - `SessionEnded(Guid sessionId, DateTimeOffset endedAtUtc)`

---

## 6. Authentication & Authorization

### Token Design (Zero-Account Auth)
- **Host Token:** 32-byte cryptographically random URL-safe string generated via `RandomNumberGenerator`. Returned once on `POST /api/v1/sessions`. Stored by the Host client (e.g., `localStorage` and/or bookmarkable `/host/{joinCode}#token=...` URL fragment so it is never logged in server access logs). Sent on Host requests via header `X-Host-Token`.
- **Participant Session Token:** 32-byte cryptographically random token issued on `POST /api/v1/sessions/join` (bound to that `sessionId`). Sent via header `X-Participant-Token`.
- **Storage Rule:** The backend **only** stores SHA-256 hashes (`host_token_hash`, `token_hash`) and compares hashes using constant-time comparison (`CryptographicOperations.FixedTimeEquals`).

### Authorization Matrix
| Action | Required Credential | Ownership / State Check |
| :--- | :--- | :--- |
| Create / Join Session | None | Join requires `session.Status == Active`. |
| View Session State | Valid `X-Participant-Token` OR `X-Host-Token` | Token must belong to `{joinCode}` / `{sessionId}`. |
| Submit Question | Valid `X-Participant-Token` OR `X-Host-Token` | `session.Status == Active`. |
| Upvote Question / Vote Poll | Valid `X-Participant-Token` | `session.Status == Active`; question not hidden; poll `Open`. |
| Manage Polls / Moderate / End Session | Valid `X-Host-Token` | Hash matches `session.host_token_hash`. Missing/invalid returns `401`/`403`. |

---

## 7. Integration & Communication Patterns

- **Real-Time Fan-Out:** All mutations commit to PostgreSQL first. Immediately after `SaveChangesAsync()` succeeds, the handler calls `ISessionBroadcaster` (wrapping `IHubContext<LivePulseHub, ILivePulseClient>`) to broadcast to `Clients.Group($"session:{sessionId}")`.
- **Reconnection & State Sync:** SignalR clients use `.withAutomaticReconnect()`. On `onreconnected`, the frontend calls `GET /api/v1/sessions/{joinCode}/state` to reconcile any missed events during the disconnect window.
- **Concurrency Handling:**
  - **Poll Vote:** Execute inside a DB transaction: insert `PollVote` (relying on `UNIQUE (poll_id, participant_session_id)`—catching Postgres `23505` unique violation and returning `409 Conflict`), and atomically increment `poll_options.vote_count = vote_count + 1` via `ExecuteUpdateAsync`.
  - **Question Upvote Toggle:** Execute inside a DB transaction: attempt delete of existing `QuestionUpvote`; if 0 rows deleted, insert `QuestionUpvote` and increment `upvote_count`; if 1 row deleted, decrement `upvote_count`. Never read-modify-write counters in C# memory.
- **Background Jobs / External APIs:** None required for MVP.

---

## 8. Cross-Cutting Concerns

- **Input Validation:** Every write DTO has a `FluentValidation` `AbstractValidator<T>` enforced via a Minimal API `IEndpointFilter`. Rules enforce trimmed non-empty strings, max lengths (Title: 120, DisplayName: 40, Question: 500, Poll Prompt: 200, Option: 100), and 2–10 unique poll options.
- **Exception Handling:** Global `IExceptionHandler` maps:
  - Validation errors → `400 Bad Request` (`ProblemDetails`)
  - Missing/invalid token → `401 Unauthorized` / `403 Forbidden`
  - Unknown session/question/poll → `404 Not Found`
  - Duplicate vote, ended session, or second open poll → `409 Conflict`
  - Unhandled exceptions → `500 Internal Server Error` (generic message, full exception logged with `TraceId`).
- **Security:**
  - **XSS:** Backend treats all text as plain text; React escapes output by default (never use `dangerouslySetInnerHTML`).
  - **Rate Limiting:** Built-in ASP.NET Core `FixedWindowLimiter` (e.g., 10 questions/min and 30 votes/upvotes/min per participant token/IP; 5 session creations/min per IP) returning `429 Too Many Requests`.
  - **CORS:** Explicit allowlist of configured frontend origins with `AllowCredentials()` if needed for SignalR.
- **Logging & Observability:** Structured logging (`SessionId`, `JoinCode`, `TraceId`) at `Information` for lifecycle events (session created/ended, poll opened/closed) and `Warning` for auth failures/rate limits. Never log raw `X-Host-Token` or `X-Participant-Token`. Expose `/health` checking PostgreSQL connectivity.

---

## 9. Testing Strategy

| Test Type | Scope & Tools | Key Scenarios to Cover |
| :--- | :--- | :--- |
| **Unit Tests** (`LivePulse.UnitTests`) | `xUnit`, `FluentAssertions` | Join code generation (length=6, no ambiguous chars `0/O/1/I/L`), token hashing, FluentValidation rules (whitespace, max lengths, duplicate poll options). |
| **API & DB Integration Tests** (`LivePulse.IntegrationTests`) | `WebApplicationFactory<Program>` + `Testcontainers.PostgreSql` | Full CRUD flows, Host Token `401`/`403` enforcement, Ended session `409` rejection, Hidden/Deleted question exclusion, One-Open-Poll constraint. |
| **Concurrency Tests** | Parallel `Task.WhenAll` HTTP calls against real Postgres | 10 concurrent duplicate vote requests from the same `ParticipantToken` result in exactly 1 vote recorded and `vote_count == 1`; concurrent upvote toggles stay consistent. |
| **Real-Time SignalR Tests** | `HubConnection` (`Microsoft.AspNetCore.SignalR.Client`) | Client joins session group, triggers REST mutation, asserts SignalR event (`QuestionCreated`, `PollVoteUpdated`, `QuestionRemoved`) is received within timeout. |

---

## 10. AI Implementation Guidelines & Task Breakdown

### Coding Standards & Guardrails for AI Agents
1. **No Raw Tokens in Logs or DB:** Always hash tokens with SHA-256 before storing or querying; never log token headers.
2. **Never Trust Client Counts:** Always compute `upvote_count` and `vote_count` server-side via atomic SQL updates inside transactions.
3. **Always Filter `IsHidden`:** Every participant-facing question query must include `.Where(q => !q.IsHidden)`.
4. **Broadcast After Commit:** Never call `ISessionBroadcaster` before `SaveChangesAsync()` / transaction commit succeeds.
5. **Keep Endpoints Thin:** Put validation in `AbstractValidator<T>`, auth in endpoint filters/helpers, and DB logic in module handlers.
6. **Consistent Errors:** Return `TypedResults.Problem(...)` or throw domain exceptions mapped by `IExceptionHandler`—never return ad-hoc anonymous error objects.

### Ordered Implementation Task Breakdown
1. **Project Scaffold & Infrastructure:** Create solution (`LivePulse.Api`, `LivePulse.UnitTests`, `LivePulse.IntegrationTests`), configure EF Core + Npgsql, global `IExceptionHandler` (`ProblemDetails`), `/health`, and rate limiting.
2. **Database Schema & Initial Migration:** Implement all 7 entities, `IEntityTypeConfiguration<T>` classes (including partial unique indexes and unique constraints), `LivePulseDbContext`, and initial migration.
3. **Auth & Code Generation Utilities:** Implement 6-char join code generator, cryptographic token generator + SHA-256 hasher, and `X-Host-Token` / `X-Participant-Token` resolution helpers.
4. **Sessions Module:** Implement `POST /sessions`, `POST /sessions/join`, `GET /sessions/{joinCode}/state`, and `POST /sessions/{sessionId}/end` + unit/integration tests.
5. **Questions Module:** Implement submit, upvote toggle (atomic transaction), mark answered, hide, and delete endpoints + concurrency integration tests.
6. **Polls Module:** Implement create, open (enforcing 1 open poll), close, and vote (atomic transaction) endpoints + concurrency integration tests.
7. **SignalR Real-Time Module:** Implement `LivePulseHub`, `ILivePulseClient`, `SessionBroadcaster`, wire broadcasts into Sessions/Questions/Polls handlers, and add SignalR integration tests.
8. **Simple Frontend SPA:** Build `frontend/` (Join/Create view, Participant Q&A + Poll view, Host Moderation + Poll Control view) with SignalR auto-reconnect state sync.
