---
plan_id: 001-persistent-tasks-in-postgres-with-web-ui
spec: 001-persistent-tasks-in-postgres-with-web-ui
feature: Tasks persist in a Postgres database of the system and are listed and created in the web UI
gitops_app: ika100-demo/taskboard45-gitops
status: draft
repos:
  - id: taskboard45-gitops
    shape: gitops-app
    summary: Postgres database for the Task API and the Task API address for the web UI
    acs: [AC-001.1, AC-001.4, AC-001.6]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard45-api}
      - {env: {API_URL: 'http://taskboard45-api'}, component: taskboard45-web}
    depends_on: []
    done: false
  - id: taskboard45-api
    shape: service-python
    summary: Store tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3]
    criteria:
      - "Given a task was created with `POST /tasks` `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-15\"}`, when the service process is stopped and a new one is started against the same database (`DATABASE_URL`), then `GET /tasks` answers `200` with that task, with the same `id`, `title` and `due_date` (system AC-001.1)"
      - "Given two instances of the service use the same database, when a task is created through one of them, then `GET /tasks` on the other returns it, and both return the same list in the same order (system AC-001.1)"
      - "Given the database is unreachable or does not answer within its timeout (connect 2 s, statement 3 s), when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is `503` with exactly the JSON body `{\"detail\": \"Task storage unavailable\"}`, and `/health` and `/ready` still answer `200` (system AC-001.2)"
      - "Given a `POST /tasks` with a valid body was answered `503` because the database became unreachable during the create, when the database is reachable again, then `GET /tasks` does not contain a task with that title (system AC-001.2)"
      - "Given the database holds no task, when a client sends `GET /tasks`, then the response is `200` with the empty JSON array `[]` (system AC-001.3) (replaces AC-001.4)"
      - "Given the service stores tasks in the database, when a client creates and lists tasks, then the `201` create response and the `200` list hold exactly `id`, `title` (trimmed) and `due_date` (`YYYY-MM-DD` or `null`), the list is oldest first, and a `POST /tasks` whose `title` is missing, not a string, empty or whitespace-only after trimming or longer than 200 characters, or whose `due_date` is not a `YYYY-MM-DD` calendar date or `null`, is answered `422` with FastAPI's native body naming the field and stores nothing (system AC-001.3)"
    arguments: |
      Connection from DATABASE_URL (and the PG* variables) that the platform injects through `uses: postgres`; the service
      creates its table itself at startup, idempotently. Oldest-first needs a server-side insertion order column that is
      never exposed. Readiness must not depend on the database, so that a client gets the contract's 503 body instead of a
      gateway error while the database is down. No migration of in-memory tasks (system non-goal).
    depends_on: []
    done: false
  - id: taskboard45-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given the Task API at `API_URL` answers `GET /tasks` with \"Buy milk\" (`due_date` `2027-01-15`) and then \"Call Anna\" (`due_date` `null`), when a person opens the start page `/`, then the page lists both tasks in that order, each with its title, \"Buy milk\" with `2027-01-15` and \"Call Anna\" with \"No due date\" (system AC-001.4)"
      - "Given `GET /tasks` answers `200` with `[]`, when a person opens `/`, then the page shows \"No tasks yet\" and the create form with a title field and a date input for the due date (system AC-001.5)"
      - "Given the start page, when a person enters the title \"Water plants\" and the due date 2027-02-01 and submits the form, then the web server sends `POST /tasks` `{\"title\": \"Water plants\", \"due_date\": \"2027-02-01\"}` to `API_URL` (an empty date input sends `\"due_date\": null`), and on `201` the returned task appears at the end of the list with `2027-02-01` without a page reload and both fields are emptied (system AC-001.6)"
      - "Given a task was created through the form, when the person reloads `/`, then the task is still listed, because the list is read from `GET /tasks` on every request to `/` and never cached (system AC-001.6)"
      - "Given the create form, when a person submits it with an empty or whitespace-only title or a title longer than 200 characters after trimming, then the form shows \"Title must be 1 to 200 characters\" at the title field, keeps the entered values and sends no request; when the Task API answers `422` naming `title`, the form shows the same message at the title field and keeps the values (system AC-001.7)"
      - "Given `GET /tasks` cannot be reached, does not answer within 5 seconds, or answers anything but `200` with a JSON array, when a person opens `/`, then the page shows \"Tasks could not be loaded. Please try again later.\" instead of the list, and the create form is still shown (system AC-001.8)"
      - "Given `POST /tasks` cannot be reached, does not answer within 5 seconds, or answers anything but `201` or a `422` naming `title` (for example `503`), when a person submits the create form, then the form shows \"The task could not be saved. Please try again.\", keeps the entered values and adds nothing to the list (system AC-001.8)"
    arguments: |
      The browser never calls the Task API: the page is a Server Component that fetches the list server-side, and the form
      submits through a Server Action (or a route handler of this app) that calls the API server-side. API_URL is set by the
      gitops entry (http://taskboard45-api); document it in docs/env-vars.md. Replace the template's start page content.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard45-api
    overlay: dev
    apply_after: taskboard45-api
    note: the Postgres version of the API runs in dev once its PR merged; the database and DATABASE_URL are already there from the gitops entry
  - service: taskboard45-web
    overlay: dev
    apply_after: taskboard45-web
    note: the task page runs in dev once its PR merged; API_URL is already set by the gitops entry
---

## taskboard45-gitops — Postgres database for the Task API and the Task API address for the web UI

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.4, AC-001.6 · **Depends on:** []

The system declares no resource yet. AC-001.1 needs a database that outlives every Task API instance (A1: one in-cluster
Postgres of the system, used only by the Task API), so the entry declares `postgres` (type `database`) and gives
`taskboard45-api` `uses: postgres`, which injects `DATABASE_URL` and the `PG*` variables. AC-001.4 and AC-001.6 need the web
UI to reach the Task API server-side (A2, notes for the architect), so `taskboard45-web` gets `API_URL: http://taskboard45-api`,
the in-namespace address of the API's Service. Both components are already exposed in dev; no replica, resource or exposure
change is stated by the spec. The entry merges before the component PRs: the in-memory API ignores `DATABASE_URL` and the
template web site ignores `API_URL`, so nothing breaks in between.

## taskboard45-api — Store tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3 · **Depends on:** []

The API replaces its in-memory store with the Postgres database (AC-001.1), answers `503` with the contract's body when the
database is unreachable or slow, inside a transaction so that a failed create leaves no task (AC-001.2), and keeps the
request/response shapes, status codes, order and `422` validation of its spec `001-create-and-list-tasks-in-memory`
(AC-001.3, guard). Its AC-001.4 ("no task created since the service started") is replaced, because tasks now outlive a
restart. It is the provider of every rule below.

## taskboard45-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The start page `/` (A3) becomes the task board: the list oldest first with the due date as stored or "No due date" (AC-001.4,
A4, A8), the empty state (AC-001.5), the create form that appends without a reload (AC-001.6), the title check before sending
with the fixed message (AC-001.7, A5) and the two failure texts (AC-001.8, A7). All calls to the Task API run on the web
server (A2), never in the browser. It consumes the title rules below.

No `depends_on`: the API and the web UI build in parallel against the contract; the gitops entry goes first by its order.

## Contract

Provider: `taskboard45-api`, reached in the cluster at `http://taskboard45-api` (the web UI reads it from `API_URL`).
Consumer: `taskboard45-web`, server-side only. No authentication (A9). All bodies are JSON (`Content-Type: application/json`).

Task object:

| Field | Type | Notes |
|---|---|---|
| `id` | string | server-assigned, opaque, non-empty, unique; never chosen by the client |
| `title` | string | 1 to 200 characters, stored trimmed |
| `due_date` | string or `null` | calendar date `YYYY-MM-DD`; past dates accepted |

### `GET /tasks`

- `200` with a JSON array of task objects, every task, oldest created first (no paging). `[]` when there is none.
- `503` with `{"detail": "Task storage unavailable"}` when the database is unreachable or does not answer in time.

### `POST /tasks`

Request: `{"title": "<string>", "due_date": "<YYYY-MM-DD>" | null}`; `due_date` may be left out (same as `null`); unknown
fields are ignored.

- `201` with the created task object (title trimmed).
- `422` with FastAPI's native validation body (see Errors) when `title` or `due_date` breaks a rule; nothing is stored.
- `503` with `{"detail": "Task storage unavailable"}` when the database is unreachable or does not answer in time; nothing is
  stored (the create is one transaction, rolled back or never committed).

The web UI sends `due_date` as the value of a date input (`YYYY-MM-DD`) or `null` when the input is empty (A4).

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard45-api
    consumers: [taskboard45-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard45-api
    consumers: [taskboard45-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard45-api
    consumers: [taskboard45-web]
```

Lengths count characters after trimming leading and trailing whitespace on both sides: a whitespace-only title breaks
`title-min`. A `title` that is not a string is answered `422` with type `string_type`. `due_date` must be `null`, absent or a
real calendar date written `YYYY-MM-DD` (`"tomorrow"`, `"2027-02-30"` and `"2027-01-15T10:00:00"` are `422` naming
`due_date`); the web UI cannot send a malformed date because it uses a date input, so this rule has no consumer.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard45-web: fixed}
```

A `422` is FastAPI's native body: `detail` is a list of entries with `loc` (for example `["body", "title"]`), `type` (the rule
code above) and `msg`. The web UI maps an entry whose `loc` ends in `title` to its fixed text "Title must be 1 to 200
characters" at the title field (A5).

Storage failure is the one other listed error: `503` with exactly `{"detail": "Task storage unavailable"}` (A6). The web UI
treats it like any unlisted response.

Unlisted responses (any other status, a `422` not naming `title`, a body that is not JSON or not the documented shape, a
connection error or a timeout): on `GET /tasks` the start page shows "Tasks could not be loaded. Please try again later."
instead of the list; on `POST /tasks` the form shows "The task could not be saved. Please try again." and keeps the entered
values. The web UI logs the status and call through its logger; it never retries a `POST /tasks` by itself, so a create is
never sent twice.

### Timeouts

- Web UI to Task API, `GET /tasks`: 5 seconds per call, no retry; on timeout or connection error the page shows the load
  failure text.
- Web UI to Task API, `POST /tasks`: 5 seconds per call, no retry; on timeout or connection error the form shows the save
  failure text and keeps its values.
- Task API to Postgres: connect timeout 2 seconds, statement timeout 3 seconds, so the API answers `503` well inside the web
  UI's 5 seconds. A pooled connection that fails is dropped and the next request connects anew; once the database is back
  the next request succeeds without a restart.
- When Postgres is down the Task API keeps running and stays ready (`/health`, `/ready` answer `200`), so clients get the
  contract's `503` body rather than a gateway error.

## gitops-app PR

The entry PR (this repo) lands first: it declares `postgres` (type `database`), gives `taskboard45-api` `uses: postgres` and
sets `API_URL: http://taskboard45-api` on `taskboard45-web`; after Argo reconciles dev, check that the database cluster is
healthy and that the API pod has `DATABASE_URL` and the web pod has `API_URL`. Then each component's dev pin lands when its own
PR merges. After both pins, verify in dev: `POST /tasks` then a rollout restart of `taskboard45-api` still lists the task
(AC-001.1); the start page of `taskboard45-web` lists tasks and creates one that is still there after a reload (AC-001.4,
AC-001.6). Neither component has a staging instance, so no staging pin is planned.
