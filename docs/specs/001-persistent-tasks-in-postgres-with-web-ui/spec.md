---
spec_id: 001-persistent-tasks-in-postgres-with-web-ui
title: Persistent tasks in Postgres with web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web UI

## Problem

The Task API of taskboard45 keeps tasks in the memory of one running instance: every restart or redeploy loses all tasks, and two instances would each show a different list. The web site is still an empty template, so people can only reach tasks by calling the API directly. Until tasks survive a deploy and people can see and add them in a browser, taskboard45 is not usable as a task board.

## Stories

As a person using taskboard45, I want the tasks I created to still be there after the system was restarted or redeployed, so that I can rely on the board.
**Repos:** taskboard45-gitops, taskboard45-api

As a person using taskboard45, I want to see all tasks in the web UI, so that I do not need to call the API to know what is on the board.
**Repos:** taskboard45-gitops, taskboard45-web

As a person using taskboard45, I want to create a task with a title and an optional due date in the web UI, so that I can add work without a technical tool.
**Repos:** taskboard45-web, taskboard45-api

## Acceptance criteria

- **AC-001.1** Given a task was created with `POST /tasks` `{"title": "Buy milk", "due_date": "2027-01-15"}`, when every instance of the Task API is restarted or replaced by a redeploy, then `GET /tasks` still returns that task with the same `id`, `title` and `due_date`.
- **AC-001.2** Given the task database is unreachable, when a client sends `POST /tasks` with a valid body or `GET /tasks`, then the response is `503` with the JSON body `{"detail": "Task storage unavailable"}`, and once the database is reachable again no task from the failed create appears in `GET /tasks`.
- **AC-001.3** Given the Task API stores tasks in the database, when a client creates and lists tasks, then the request and response shapes, the `201`/`200` status codes, the oldest-first order and the `422` validation of `title` (1 to 200 characters after trimming) and `due_date` (`YYYY-MM-DD` or `null`) are unchanged from the in-memory version. (guard)
- **AC-001.4** Given the tasks "Buy milk" (due 2027-01-15) and then "Call Anna" (no due date) exist, when a person opens the web UI's start page, then the page lists both tasks, "Buy milk" first, each with its title and its due date shown as `2027-01-15` or as "No due date".
- **AC-001.5** Given no task exists, when a person opens the web UI's start page, then it shows the text "No tasks yet" and the create form.
- **AC-001.6** Given the web UI's start page, when a person enters the title "Water plants" and the due date 2027-02-01 in the create form and submits it, then "Water plants" with `2027-02-01` appears at the end of the list without the person reloading, the form is emptied, and the task is still listed after a page reload and in `GET /tasks`.
- **AC-001.7** Given the web UI's create form, when a person submits it with an empty or whitespace-only title, or a title longer than 200 characters, then the form shows the message "Title must be 1 to 200 characters" at the title field, keeps the entered values, and no task is created.
- **AC-001.8** Given the Task API cannot be reached or answers with an error, when a person opens the start page, then it shows "Tasks could not be loaded. Please try again later." instead of the list; and when a person submits the create form, then the form shows "The task could not be saved. Please try again." and keeps the entered values.

## Non-goals

- Editing, completing or deleting tasks; a page for a single task.
- Users, login, authentication and per-user task lists: anyone who can reach the web UI may see and create tasks (decided 2026-12-13).
- Paging, filtering, searching or sorting the list.
- Moving tasks that exist in the in-memory store at rollout into the database: they are lost at rollout (decided 2026-12-13).
- Backups and restore of the task database.

## Assumptions

- **A1** Tasks are kept in one Postgres database declared as a resource of the taskboard45 system and run in the cluster; the Task API is its only user (other option: an external managed database; affects AC-001.1, AC-001.2).
- **A2** The web UI talks only to the Task API, never to the database (other option: the web site reads the database directly; affects AC-001.4, AC-001.6).
- **A3** The task list and create form live on the web UI's start page `/` (other option: a separate `/tasks` page; affects AC-001.4 to AC-001.8).
- **A4** A due date is shown exactly as stored, `YYYY-MM-DD`, and is chosen with a date input, so the UI cannot send a malformed date (other option: a localized format such as "15 Jan 2027"; affects AC-001.4, AC-001.6).
- **A5** The web UI checks the title before sending, with the same 1 to 200 characters rule as the API; a `422` from the API is shown with the same message (other option: rely on the API's `422` alone; affects AC-001.7).
- **A6** Database unavailability is answered with `503` and `{"detail": "Task storage unavailable"}` (other option: `500` with the framework's default error; affects AC-001.2).
- **A7** UI texts are in English with the wording in AC-001.5, AC-001.7 and AC-001.8 (other option: other wording or German; affects AC-001.5, AC-001.7, AC-001.8).
- **A8** The list shows all tasks oldest first, as the API returns them; a new task is added at the end (other option: newest first; affects AC-001.4, AC-001.6).
- **A9** Anyone who can reach the web UI may see and create tasks; there is no login (user's answer, 2026-12-13; affects AC-001.4, AC-001.6).
- **A10** Tasks held in the Task API's memory at rollout are lost, with no migration (user's answer, 2026-12-13; affects AC-001.1).

## Notes for the architect

- The Task API's own spec `001-create-and-list-tasks-in-memory` (taskboard45-api repo, done) has AC-001.4 "no task has been created since the service started → `[]`" and lists persistence as a non-goal; the API's component spec derived from this plan should replace AC-001.4 there, because tasks now outlive a restart.
- The web site needs the Task API's in-namespace address as configuration of the system (an `API_URL`-style env entry), and the API needs the database through `uses: [postgres]`.
- The create flow in AC-001.6 must not depend on the browser reaching the API host directly; the web site may call the API server-side.

## Open questions

- ~~May anyone who can reach the web UI see and create tasks, without login, as with the API today? (suggested: yes, no login in this spec; dev is the only environment where the web UI is exposed; affects AC-001.4, AC-001.6)~~ Answered 2026-12-13: yes, no login; see A9 and Non-goals.
- ~~Tasks currently held in the Task API's memory are lost when the database version is rolled out; is that acceptable? (suggested: yes, no migration, they are lost on every restart today anyway; affects AC-001.1, Non-goals)~~ Answered 2026-12-13: yes, no migration; see A10 and Non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-13 created
- 2026-12-13 priority P1 proposed: P1: normal bug or feature
- 2026-12-13 open questions answered: no login (A9), in-memory tasks not migrated (A10)
- 2026-12-13 approved
- 2026-12-13 building
- 2026-12-13 done
