# Altri Ninety EOS

A team-management app modeled on Ninety's EOS edition: Scorecard (Measurables), Rocks, To-Dos and Issues, plus a live Level 10 Meeting that several browsers can join. Built for the Senior AI-First Software Engineer Assessment.

**Stack:** Next.js (TypeScript, shadcn/ui, Tailwind) · FastAPI + Tortoise ORM · PostgreSQL 17 · Server-Sent Events for live meetings.

**More documentation:** [Backend README](backend/README.md) (API setup, configuration, layout) · [Frontend README](frontend/README.md) (app setup, configuration, layout).

## Table of Contents

- [Deliverables Overview](#deliverables-overview)
- [Repository Layout](#repository-layout)
- [Setup](#setup)
  - [Signing In](#signing-in)
  - [Clock](#clock)
- [Tests](#tests)
  - [Prerequisites](#prerequisites)
  - [Fixture Strategy](#fixture-strategy)
  - [Clock Strategy](#clock-strategy)
  - [Failure Artifact](#failure-artifact)
- [Rules Report](#rules-report)
- [Assumptions](#assumptions)
- [Known Limitations](#known-limitations)
- [Implemented Bonus Tasks](#implemented-bonus-tasks)
- [AI Tools Used](#ai-tools-used)
- [Diagrams](#diagrams)
  - [Architecture Diagram](#architecture-diagram)
  - [Data Flow Diagram](#data-flow-diagram)

## Deliverables Overview

- [Docker Compose](docker-compose.yaml)
- Rules Report
  - Script ([rules_report.py](backend/rules_report.py))
  - Output JSON ([rules_report.json](backend/rules_report.json))
- [Playwright Failed Artifact](frontend/artifacts/meeting-sync-failure-trace.zip)
- [Decisions Record.md](docs/Decisions%20Record.md)
- [App Recording Loom](https://www.loom.com/share/053263bc308a462496cb43f457e96915)
- [App Architecture Explanation Loom](https://www.loom.com/share/cac4e177c96b40049d6c411673b06755)

## Repository Layout

- `backend/` — FastAPI application, Tortoise ORM models, database migrations, seed and rules-report scripts, and backend tests.
- `frontend/` — Next.js application with the workspace UI, API client, Playwright end-to-end tests, and shared components.
- `docs/` — Assessment brief, task requirements, and implementation decisions.
- `scripts/` — Cross-platform test runners for the complete backend and frontend verification suite.
- `seed.json` — Seeded companies, teams, users, memberships, and traction records.
- `docker-compose.yaml` — Local Docker environment for PostgreSQL, the API, and the frontend.

## Setup

```bash
docker compose up
```

The backend container runs migrations, loads `seed.json` and starts the API. The seed script is safe to rerun.

| Service | URL |
| :-- | :-- |
| Frontend | <http://localhost:3000> |
| API | <http://localhost:8000> |
| API docs (OpenAPI, live) | <http://localhost:8000/docs> |
| API documentation | [OpenAPI JSON](docs/Altri%20Ninety%20EOS%20API%20Documentation.openapi.json) \| [Markdown](docs/Altri%20Ninety%20EOS%20API%20Documentation.md) |

### Signing In

Enter a seeded email on the login page (no password; sign-up is out of scope). Examples: `avery@acme.test` (Admin), `blake@acme.test` (Team Member). All nine users and their roles are in `seed.json`.

### Clock

The app reads "now" from `APP_NOW` (default `2026-11-11T15:00:00Z`), not the system clock. The clock starts at that value when the backend starts and then advances in real time. To use another date: `APP_NOW=2026-12-01T15:00:00Z docker compose up --build`.

## Tests

Run everything with one command from the repository root:

```powershell
.\scripts\test.ps1
```

```bash
bash ./scripts/test.sh
```

The script stops on the first failure and exits nonzero. In order, it runs:

1. Backend tests: `unittest` discovery from `backend/`. These cover every rule in 2.6 with boundary cases, authorization (cross-team read refused, Observer writes refused, cross-team IDOR refused), concurrent Make it an Issue returning one Issue, database constraint rejections, one active meeting per team, summary-snapshot immutability and seed idempotency.
2. Frontend lint, TypeScript typecheck and production build.
3. Two Playwright end-to-end tests from `frontend/e2e/`:
   - the meeting synchronization test: two independent browser contexts where the facilitator advances the agenda and the second browser follows;
   - the source-to-Issue test: a Team Member creates Issues from an overdue To-Do and an off-track Rock ("Make it an Issue"), then verifies they persist across a reload.

### Prerequisites

`uv`, Node.js/npm, the PostgreSQL client tools (`pg_isready`, `pg_dump`, `createdb`, `pg_restore`, `dropdb`) on `PATH`, and `backend/.env` (copy `backend/.env.example`) pointing at a reachable PostgreSQL database that is already migrated and seeded. The Compose database does not publish a port by default, so for the tests either add `ports: ["5432:5432"]` to the `db` service (then use `DB_HOST=localhost` with the credentials in `docker-compose.yaml`) or use a local PostgreSQL and run `uv run tortoise migrate && uv run python seed.py` in `backend/`.

### Fixture Strategy

The script takes a read-only `pg_dump` of the configured database, restores it into a uniquely named `altri_test_<id>` database, and points both the backend tests and a temporary API server at that copy. The snapshot supplies the schema (including constraints) and the seed records. Tests delete the rows they create, and the script drops only its own `altri_test_<id>` database on exit, so the development database is never reset or modified.

### Clock Strategy

The script sets `APP_NOW=2026-11-11T15:00:00Z` explicitly, and tests freeze the application clock to it. Week boundaries use America/Chicago (Monday 00:00 to Sunday 23:59:59), and tests cover instants just before and at the Monday boundary, so UTC conversion and daylight saving are exercised. For the e2e test, the script starts the API and the built frontend on free local ports.

### Failure Artifact

Playwright retains traces on failure in `frontend/test-results/`, and the script copies each failure trace to `frontend/artifacts/`. A committed example is `frontend/artifacts/meeting-sync-failure-trace.zip`.

## Rules Report

One command prints every computed value from section 2.6 as JSON, in the format from the starter README. Everything is derived from the data and `APP_NOW`:

```bash
docker compose exec -T backend uv run --no-sync python rules_report.py > backend/rules_report.json
# at another date:
docker compose exec -T -e APP_NOW=2026-12-01T15:00:00Z backend uv run --no-sync python rules_report.py
```

The committed output for a freshly seeded database at the default `APP_NOW` is `backend/rules_report.json`.

## Assumptions

- A week runs Monday to Sunday in America/Chicago. The "last closed week" is the full week before the current one. A meeting's reviewed week is the week before the week it started.
- Make it an Issue is allowed only on off-track cells. Repeating it for the same unsolved Measurable and week returns the existing Issue. Once that Issue is solved, a new one can be created.
- A To-Do's due date is 7 calendar days after creation, in company time.
- Observers can join meetings and read everything, but cannot write, facilitate, rate or own anything. Admins act as Team Members in every team.
- Attendees are users who joined the meeting. Only attendees who are Admins or Team Members can rate, and only during Conclude.
- A meeting's "Issues solved / To-Dos created during the meeting" are the records whose timestamps fall between the meeting's start and end for that team.
- Login is by seeded email only, with no password.

## Known Limitations

- Live updates use SSE with a short server-side DB poll per connection. It is simple and works across workers, but it will not scale to many concurrent meetings without a pub/sub layer (Postgres LISTEN/NOTIFY or Redis).
- The in-process lock in Make it an Issue is only an optimization. Correctness comes from the partial unique indexes in Postgres, and the lock does not coordinate across workers.
- Meeting state transitions are not row-locked, so two simultaneous transitions from the same facilitator could race.
- Meeting activity is attributed by timestamp window, not by a stored meeting reference.
- The test script needs a host-reachable PostgreSQL and the PostgreSQL client tools installed (see Tests).

## Implemented Bonus Tasks

- **Make a Rock an Issue:** Team Members and Admins can create an Issue from an off-track Rock with an overdue milestone. The Issue links back to its source Rock, and an existing unsolved Issue is shown instead of creating a duplicate.
- **Make an overdue To-Do an Issue:** Team Members and Admins can create an Issue from an overdue, incomplete To-Do. The Issue links back to its source To-Do; an existing unsolved Issue is shown instead of creating a duplicate.
- Both actions preserve the source title as the Issue title. After an Issue is solved, the source can be converted again to create a new Issue.

## AI Tools Used

- **GitHub Copilot [GPT-6 Luna, GPT-6.1 Sol]**: Most of the frontend codes, database seeding script ([seed.py](backend/seed.py)).
- **ChatGPT Codex [GPT-6 Luna, GPT-5.6 Terra]**: Error fixes on the frontend, minor error fixes on the backend, custom migration file codes, later added frontend and backend testing codes, rules report script ([rules_report.py](backend/rules_report.py)), testing scripts ([scripts/](scripts/)).
- **Antigravity Agent [Gemini 3.8 Flash, Gemini 4 Hydrogen]**: Initial testing codes.
- **Claude [Sonnect 5.5]**: README files.

## Diagrams

### Architecture Diagram

```mermaid
---
config:
  theme: neutral
  look: neo
  layout: elk
---
flowchart TB
    USERS["Users<br/>Admins · Team Members · Observers"]

    subgraph COMPOSE["Docker Compose Deployment"]
        direction LR

        subgraph FE["Frontend Container · Next.js 16 / React 19 · :3000"]
            direction TB
            PAGES["Pages and UI Components<br/>Login · Team Workspace · Meeting"]
            PROVIDER["TeamWorkspaceProvider<br/>Shared State · Token Refresh"]
            API["REST API Client<br/>Fetch · Bearer JWT"]
            SSE["Meeting SSE Client"]

            PAGES --> PROVIDER
            PROVIDER --> API
            PROVIDER --> SSE
        end

        subgraph BE["Backend Container · FastAPI / Python 3.13 · :8000"]
            direction TB
            GUARDS["Middleware and Authorization<br/>CORS · JWT · Team / Role Checks"]
            ROUTERS["API Routers<br/>Auth · Company · Traction"]
            VIEWS["View Functions<br/>Authentication · Workspace CRUD<br/>Meetings · SSE"]

            subgraph HELPERS["Domain and Application Helpers"]
                direction LR
                RULES["Domain Rules<br/>EOS Rules · Conversions"]
                SUMMARY["Summary Builder"]
                CLOCK["Application Clock<br/>APP_NOW · America/Chicago"]
            end

            ORM["Tortoise ORM<br/>Models · Validators"]

            GUARDS --> ROUTERS --> VIEWS
            VIEWS --> RULES
            VIEWS --> SUMMARY
            VIEWS --> CLOCK
            VIEWS --> ORM
        end

        subgraph DB["PostgreSQL 17 · Persistent Volume"]
            direction TB
            USERS_DB["User · Membership"]
            COMPANY["Company · Team"]
            SCORE["Measurable · Score"]
            ROCK["Rock · Milestone"]
            ISSUE["Issue"]
            TODO["Todo"]
            MEETING["Meeting · MeetingAttendee"]
        end

        MIGRATIONS["Backend Startup<br/>Migrations · Seed"]

        ORM <-->|"asyncpg"| DB
        MIGRATIONS -->|"Initialize schema and seed data"| DB
    end

    USERS --> FE
    FE <-->|"HTTP / HTTPS · REST · JSON · Bearer JWT"| BE
    BE -->|"Server-Sent Events · Meeting Updates"| FE

    style COMPOSE fill:#f8fafc,stroke:#64748b,stroke-width:2px,stroke-dasharray: 5 5,color:#0f172a
    style FE fill:#eef2ff,stroke:#4f46e5,stroke-width:2px,color:#1e1b4b
    style BE fill:#ecfdf5,stroke:#059669,stroke-width:2px,color:#064e3b
    style HELPERS fill:#fffbeb,stroke:#d97706,stroke-width:1.5px,color:#78350f
    style DB fill:#f5f5f4,stroke:#57534e,stroke-width:2px,color:#1c1917
```

### Data Flow Diagram

```mermaid
---
config:
  theme: redux-color
  look: neo
  layout: elk
---
flowchart LR
    subgraph LEGEND["Legend · Arrow Conventions"]
        direction LR
        L1["Source"] -->|"Request or Data Flow"| L2["Target"]
        L3["Client"] <-->|"REST Request (Bearer JWT) / JSON Response"| L4["Backend"]
        L5["SSE Stream"] -.->|"Async SSE Event"| L6["Client"]
    end

    subgraph Client["Client (Browsers · Next.js 16 App)"]
        direction TB
        C1["1. Login UI & sessionStorage<br/>JWT Access & Refresh Tokens"]
        C2A["2a. Auth & Team Discovery<br/>GET /auth/me · GET /auth/teams"]
        C2B["2b. Workspace Data Init<br/>TeamWorkspaceProvider (Promise.all)"]
        C3["3. Workspace UI<br/>Measurables/Scores · Rocks · Issues · To-Dos"]
        C4["4. Live Meeting UI<br/>Lifecycle · Join · Ratings · Meeting To-Dos/Issues"]
        C5_MEET["5a. SSE Handler: meeting_state<br/>Update Live Meeting UI"]
        C5_WS["5b. SSE Handler: workspace_updated<br/>Trigger REST Workspace Refetch"]

        C1 --> C2A
        C2A -->|"Selected Team"| C2B
        C2B -->|"Hydrate State"| C3
        C2B -->|"Hydrate State"| C4
        C5_WS -->|"REST Refetch"| C2B
        C5_MEET -->|"Live State"| C4
    end

    subgraph Backend["Backend Process (FastAPI)"]
        direction TB
        AUTHZ["Protected Operations Guard<br/>JWT Auth · Team Membership · Role Check"]
        B1["Auth Views<br/>POST /auth/login · /auth/refresh"]
        B2A["Auth & Team Views<br/>Resolve User & Accessible Teams"]
        B2B["Workspace Init Views<br/>Members · Scorecard · Rocks · Issues · To-Dos"]
        B3["Workspace Views<br/>CRUD · APP_NOW · Make It an Issue:<br/>Rock / Overdue To-Do / Measurable"]
        B4["Meeting State View<br/>POST /meetings/state<br/>Start -> IDS -> Conclude -> End"]
        B4A["Meeting Actions & Ratings<br/>POST /attendees · POST /ratings"]
        B4S["Summary Builder<br/>Snapshot Saved on End"]
        B5["SSE Stream (/meetings/{id}/sse)<br/>Polls Database Every 0.5s"]

        B4 -->|"On End"| B4S
        AUTHZ -.->|"Enforced on 2a–5"| B2B
    end

    subgraph DB["Data Store (PostgreSQL 17)"]
        direction TB
        D1["User · Membership"]
        D2["Company · Team"]
        D3["Measurable · Score · Rock<br/>Milestone · Issue · Todo"]
        D4["Meeting (incl. summary field)<br/>MeetingAttendee"]
    end

    C1 <-->|"1. POST /auth/login (Email / JSON)"| B1
    B1 <-->|"Read User"| D1

    C2A <-->|"2a. REST Request (Bearer JWT) / JSON Response"| B2A
    B2A <-->|"Read User, Membership"| D1
    B2A <-->|"Read Team"| D2

    C2B <-->|"2b. Parallel REST Requests (Bearer JWT) / JSON"| B2B
    B2B <-->|"Read Members & Workspace Entities"| D3

    C3 <-->|"3. REST Request (Bearer JWT) / JSON Response"| B3
    B3 <-->|"Read/Write Workspace Entities"| D3

    C4 <-->|"4a. REST Lifecycle (Bearer JWT) / JSON"| B4
    C4 <-->|"4b. REST Join & Ratings (Bearer JWT) / JSON"| B4A
    B4 <-->|"Read/Write Meeting & Initial Attendee"| D4
    B4A <-->|"Write Attendee & Rating"| D4
    B4S -->|"Persist Snapshot in Meeting.summary"| D4

    DB -->|"5. Poll Every 0.5s"| B5
    B5 -.->|"event: meeting_state"| C5_MEET
    B5 -.->|"event: workspace_updated"| C5_WS

    classDef client fill:#eef2ff,stroke:#4f46e5,stroke-width:1.5px,color:#1e1b4b
    classDef backend fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#064e3b
    classDef data fill:#f5f5f4,stroke:#78716c,stroke-width:1.5px,color:#1c1917
    classDef guard fill:#fef2f2,stroke:#dc2626,stroke-width:1.5px,stroke-dasharray: 4 4,color:#7f1d1d

    class C1,C2A,C2B,C3,C4,C5_MEET,C5_WS client
    class B1,B2A,B2B,B3,B4,B4A,B4S,B5 backend
    class D1,D2,D3,D4 data
    class AUTHZ guard
```
