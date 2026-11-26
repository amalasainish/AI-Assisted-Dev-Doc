# Product Requirements Document (PRD): LivePulse

**Version:** 1.0 (MVP)  
**Target Stack Constraint:** Single modular monolith backend (.NET 8/9 + SignalR + SQL database) with a simple web frontend.

---

## 1. Overview & Problem Statement

### Problem
During tech talks, workshops, and team meetings, audience engagement suffers from two common friction points:
1. **Lost or chaotic Q&A:** Spoken questions are hard to hear, favor the loudest participants, and interrupt flow. Chat-based questions get buried in scrolling messages and lack prioritization.
2. **Slow, high-friction feedback:** Existing polling/Q&A tools often require account creation, app downloads, or paid licenses, causing low participation.

### Solution
**LivePulse** is a lightweight, zero-signup real-time Q&A and live polling web application. A Host creates a session in seconds and shares a 6-character join code. Participants join from any browser, submit and upvote questions, and vote in live polls—with all state changes synchronized in real time across every connected client.

---

## 2. Target Users & Personas

| Persona | Description | Primary Goals |
| :--- | :--- | :--- |
| **Host** (Speaker / Organizer / Facilitator) | Runs a talk, workshop, or team meeting. | Create a session quickly, collect and prioritize audience questions, moderate inappropriate content, and run live polls to gauge room sentiment. |
| **Participant** (Attendee / Team Member) | Joins an active session via a browser on mobile or desktop. | Join with zero friction (no account), ask questions, upvote questions they want answered, and vote in live polls with immediate visual feedback. |

---

## 3. Core User Journeys

### Journey 1: Host Creates and Manages a Session
1. Host opens LivePulse and selects **Create Session**, entering a session title (and optional host display name).
2. System creates the session, generates a unique 6-character join code (e.g., `LAZ429`), and issues a private **Host Control Token** (stored client-side and/or embedded in a private host URL).
3. Host shares the join code (or join link) with the audience.
4. Host views the live Host Dashboard showing incoming questions (sorted by upvote count) and poll controls.
5. Host can end/close the session when the event concludes.

### Journey 2: Participant Joins a Session
1. Participant opens LivePulse and enters the 6-character join code (or opens a direct join URL containing the code).
2. Participant optionally enters a display name; if left blank, they appear as `Anonymous`.
3. System issues/retrieves a persistent **Participant Session Token** (bound to that browser/session) and connects the client to the session's real-time channel.
4. Participant sees the current Q&A list and any active poll immediately.

### Journey 3: Participant Submits & Upvotes Questions
1. Participant types a question and submits it.
2. System validates and persists the question, then broadcasts it to the Host and all connected Participants in real time.
3. Other Participants see the new question appear without refreshing and can click **Upvote** (or toggle their upvote off).
4. Upvote counts update in real time and the question list re-sorts according to the active sort order.

### Journey 4: Host Moderates Questions
1. Host reviews incoming questions on the Host Dashboard.
2. Host can **Mark as Answered** (visually distinguishes answered questions and optionally moves them to an answered state/section).
3. Host can **Hide** or **Delete** inappropriate/off-topic questions.
4. Hidden/deleted questions are immediately removed from all Participant views in real time.

### Journey 5: Host Runs a Live Poll & Participants Vote
1. Host creates a poll with a question prompt and 2–10 answer options, then opens it (or creates it directly in an **Open** state).
2. All connected Participants immediately see the active poll and its options.
3. Each Participant selects an option and submits their vote.
4. System records the vote, prevents duplicate voting by the same Participant session, and broadcasts updated vote counts/percentages to the Host and Participants in real time.
5. Host clicks **Close Poll** when voting is complete; Participants can no longer submit or change votes, and final results remain visible.

---

## 4. Functional Requirements

### Session Management
- **FR-1:** The system shall allow any user to create a new event session with a required title (max 120 characters).
- **FR-2:** Upon session creation, the system shall generate a unique, case-insensitive 6-character alphanumeric join code (excluding visually ambiguous characters such as `0/O`, `1/I/L`) for active sessions.
- **FR-3:** Upon session creation, the system shall issue a secret **Host Token** that authorizes all host-only actions for that session.
- **FR-4:** The system shall allow Participants to join an active session using the 6-character join code without creating an account or logging in.
- **FR-5:** The system shall allow Participants to provide an optional display name (max 40 characters) when joining, defaulting to `Anonymous` if omitted.
- **FR-6:** The system shall assign a unique **Participant Session Token** per browser/participant per event session to track identity and enforce vote/upvote uniqueness across page reloads.
- **FR-7:** The Host shall be able to end/close a session, preventing any new questions, upvotes, or poll votes while preserving read-only visibility (or displaying a "Session Ended" state).

### Q&A & Upvoting
- **FR-8:** Participants (and the Host) shall be able to submit text questions (1–500 characters) to an active session.
- **FR-9:** Participants shall be able to upvote any visible, unanswered question in the session, and toggle (remove) their upvote.
- **FR-10:** The system shall enforce at most one active upvote per Participant Session Token per question.
- **FR-11:** The Q&A feed shall display each question's text, author display name (or `Anonymous`), timestamp, upvote count, and answered status.
- **FR-12:** By default, unanswered questions shall be ordered by upvote count descending, with ties broken by creation time (oldest or newest consistently—see Open Questions).

### Moderation
- **FR-13:** Only the authenticated Host (valid Host Token) shall be able to mark a question as **Answered** (and unmark if needed).
- **FR-14:** Only the authenticated Host shall be able to **Hide** or **Delete** a question.
- **FR-15:** Hidden or deleted questions shall not be returned to Participants on initial load or real-time updates.

### Live Polling
- **FR-16:** Only the authenticated Host shall be able to create, open, and close polls within their session.
- **FR-17:** A poll shall consist of a question prompt (max 200 characters) and 2–10 distinct answer options (max 100 characters each).
- **FR-18:** Participants shall be able to cast one vote in an **Open** poll.
- **FR-19:** The system shall enforce at most one vote per Participant Session Token per poll.
- **FR-20:** Poll results shall display per-option vote counts, percentages, and total votes cast.
- **FR-21:** Once a poll is **Closed**, the system shall reject any further vote submissions for that poll.

### Real-Time Synchronization
- **FR-22:** New questions, upvote count changes, question moderation actions (answered, hidden, deleted), poll state changes (opened, closed), poll vote tallies, and session end events shall be pushed in real time via SignalR to all clients connected to that session.
- **FR-23:** Upon initial join or reconnection after a temporary network drop, the client shall fetch/resynchronize the full current session state (active/closed polls, visible questions, and the participant's own vote/upvote state).

---

## 5. Non-Functional Requirements

- **NFR-1 (Latency):** Real-time updates (new question, upvote, vote tally, moderation) should propagate to connected clients in under 500ms under normal network conditions.
- **NFR-2 (Concurrency & Integrity):** Concurrent upvotes or poll votes must be handled atomically at the database/service layer so counts never drift and duplicate votes cannot bypass checks via race conditions.
- **NFR-3 (Security & Authorization):**
  - Host actions must require cryptographic/unguessable Host Token validation on every HTTP request and SignalR hub invocation; knowing the 6-character join code must never grant host privileges.
  - All user-submitted text (session title, display name, questions, poll prompts/options) must be safely escaped/encoded to prevent XSS.
  - Basic rate limiting should protect session creation, question submission, and voting endpoints against spam/abuse.
- **NFR-4 (Reliability & Persistence):** All sessions, questions, upvotes, polls, and votes must be persisted in the SQL database (surviving server restarts).
- **NFR-5 (Scalability - MVP Scope):** Single-instance modular monolith deployment must comfortably support at least 200 concurrent connected participants in a single session and multiple concurrent sessions.
- **NFR-6 (Usability & Responsiveness):** Web UI must be mobile-first and usable on smartphones (for audience members) as well as desktop browsers (for hosts/presenters).
- **NFR-7 (Maintainability):** Backend must follow a clean modular monolith structure in .NET 8/9 (clear separation of Sessions, Q&A, Polls, and Real-Time/SignalR notification concerns) with automated integration/unit tests for core business rules.

---

## 6. Business Rules & Constraints

1. **Strict Host Authorization:** Only requests presenting the session's valid Host Token may create/open/close polls, mark questions answered, hide/delete questions, or end the session.
2. **One Vote / One Upvote Per Participant Session:**
   - A Participant Session Token cannot hold more than 1 upvote on the same question.
   - A Participant Session Token cannot hold more than 1 vote on the same poll.
   - Duplicate submission attempts (e.g., double-clicks or parallel API calls) must be idempotent or rejected with a clear conflict/validation response.
3. **Immutable Poll Options After Open:** Once a poll is opened (or has received votes), its question text and options cannot be edited to preserve result integrity.
4. **One Active Poll at a Time (MVP Simplification):** Only one poll may be in the **Open** state per session at any given time; opening a new poll requires closing the current open poll (or automatically closes it—see Open Questions).
5. **No Actions on Ended Sessions:** When a session is **Ended**, all write operations (submit question, upvote, vote, create/open poll) are rejected.
6. **Join Code Uniqueness & Collision Handling:** Join codes must be unique among all active (non-ended) sessions; generation must retry on collision.
7. **Input Validation & Empty Content:** Whitespace-only titles, questions, or poll options must be rejected.
8. **Technology Constraint:** Single modular monolith backend (.NET 8/9 + SignalR + SQL database) with a simple frontend (no microservices, no external message brokers required for MVP).

---

## 7. Acceptance Criteria

### Session Creation & Joining
- **AC-1:** Given a user submits a valid session title, a session is created with a 6-character join code and a Host Token; navigating to the Host view with the Host Token displays the management controls.
- **AC-2:** Given an active join code, a Participant can join without login, optionally set a display name, and receive a Participant Session Token.
- **AC-3:** Given an invalid or ended join code, attempting to join returns a clear, user-friendly error message.

### Q&A & Upvoting
- **AC-4:** When a Participant submits a valid question, it is saved to SQL and appears on the Host's and all other connected Participants' screens within 1 second without a page refresh.
- **AC-5:** When a Participant upvotes a question, the count increments by 1 across all connected clients in real time; clicking upvote again removes their upvote and decrements the count by 1.
- **AC-6:** If a Participant refreshes the page or sends concurrent duplicate upvote requests, their upvote count for that question remains at most 1.

### Moderation
- **AC-7:** When the Host marks a question as Answered, all connected clients immediately see the question's Answered state.
- **AC-8:** When the Host hides or deletes a question, it immediately disappears from all Participant screens and does not reappear on page refresh.
- **AC-9:** If a Participant attempts to call any moderation or poll management endpoint without the valid Host Token, the server rejects the request with `401 Unauthorized` or `403 Forbidden`.

### Live Polling
- **AC-10:** When the Host creates and opens a poll, all connected Participants immediately see the poll and can cast a vote.
- **AC-11:** When a Participant votes, the poll tallies and percentages update in real time for the Host and all Participants, and the Participant's UI reflects their selected choice.
- **AC-12:** Attempting to vote twice in the same poll with the same Participant Session Token is rejected/prevented, and the vote count only increments once.
- **AC-13:** When the Host closes a poll, Participants immediately see the poll as closed, cannot submit new votes, and any direct API vote attempt is rejected.

---

## 8. Scope

### In Scope (MVP)
- Host session creation with 6-character join code and secret Host Token.
- Anonymous/display-name Participant join flow (no user accounts or passwords).
- Real-time Q&A: submit question, upvote/un-upvote, sort by upvotes.
- Host Q&A moderation: mark answered, hide/delete question.
- Real-time single-choice live polls: create, open, vote, close, live results.
- Duplicate vote/upvote prevention per Participant Session Token.
- Real-time updates via SignalR + reconnection state sync.
- Persistent storage in SQL database via .NET 8/9 modular monolith.
- Simple, responsive web UI for Host and Participant views.

### Out of Scope (for now)
- User accounts, OAuth/SSO, email/password authentication, or user profiles.
- Multi-host co-moderation or role-based team permissions.
- Multiple-choice (multi-select) polls, word clouds, ratings, or quiz scoring/timers.
- Threaded replies/comments on questions or emoji reactions.
- Exporting Q&A/poll results to CSV, PDF, or external integrations (Slack, Teams, Zoom).
- Custom branding, themes, or QR code generation (can be added post-MVP).
- Multi-region horizontal scaling / Redis SignalR backplane.
- Profanity auto-filtering or AI question grouping/summarization.

---

## 9. Assumptions & Open Questions

### Assumptions
- **Browser-based session identity is sufficient for MVP:** Preventing duplicate votes via a server-issued Participant Session Token (stored in `localStorage` or an HTTP-only cookie) is acceptable; strict anti-cheating against someone clearing browser storage or using incognito mode is not required without user accounts.
- **Host keeps their Host URL/Token:** If the Host clears browser storage and did not bookmark/save their private Host link, they cannot recover host control for that session in MVP.
- **Single-choice polls only:** MVP polls allow selecting 1 option per participant.

### Open Questions (Clarify Before Architecture)
1. **Poll Results Visibility:** Should Participants see live poll results *immediately* as votes come in, only *after* they have voted, or only *after* the Host closes the poll? (Current PRD assumes live results are visible immediately; confirm if hidden-until-voted/closed is needed.)
2. **Changing a Poll Vote:** Once a Participant votes in an **Open** poll, should their vote be final, or should they be allowed to change their selection until the poll closes?
3. **One Active Poll Rule:** When the Host opens a new poll while another is already open, should the system block it until the Host manually closes the first poll, or automatically close the previous poll?
4. **Question Tie-Breaking & Answered Placement:** When two questions have the same upvote count, should newer or older questions appear first? Should answered questions stay inline (with an "Answered" badge) or move to a separate "Answered" tab/section?
5. **SQL Database Choice:** Which SQL database engine is preferred for the .NET 8/9 monolith (e.g., **PostgreSQL**, **SQL Server**, or **SQLite** for local/lightweight deployment)?
6. **Frontend Approach:** Should the simple frontend be **server-rendered/integrated** in .NET (e.g., Blazor / Razor Pages + minimal JS) or a **lightweight SPA** (e.g., React/Vite or vanilla TypeScript) served alongside the API?
7. **Host Token Delivery:** Should Host authorization use a **private Host URL** (e.g., `/host/{hostToken}` so the Host can bookmark or open it on another device) or purely a browser-stored token/cookie?
