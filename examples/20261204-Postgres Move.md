---
title: "Continue: Postgres Move"
date: 2026-12-04
status: active
pickup: shell
tags: [continue]
---

# Continue: Postgres Move

> **How to use this doc.** Resume with "resume postgres move". Find your row in *Pickup by agent*, read the files it names, and start at *Next actions*. Skip Agent notes meant for other agents. Supersedes: none.

*This is a made-up example to show what a filled-in continue doc looks like.*

## 1. What this is

Move `myapp`, a small Flask app for tracking household chores, from SQLite to Postgres. SQLite locks up when two people save at the same time, and the app is about to get a second user. The goal is the same app, same data, running on Postgres in a container on the same machine.

## 2. Where things stand

### Done and verified
- Postgres 16 runs in Docker as container `myapp-db` (`docker ps` shows it healthy).
- `migrations/0001_init.sql` creates all four tables; applied cleanly to the new database.
- SQLite data exported to `export/` as CSV, 1,284 rows across four tables (row counts checked with `wc -l`).
- Commits `a1b2c3d` and `e4f5a6b` on branch `postgres-move`, pushed.

### In flight
- `scripts/import.py` loads the CSVs. Three tables import; `chores` fails on dates (see Gotchas).

### Not started
- Point the app at Postgres through `DATABASE_URL`.
- Run the test suite against Postgres.
- Switch production over and keep the SQLite file as a backup for a week.

## 3. Next actions, in order

1. `[any]` Fix date parsing in `scripts/import.py` for the `chores.due` column (format is `MM/DD/YYYY`, not ISO).
2. `[shell]` Re-run `python scripts/import.py` and compare row counts with `export/` (expect 1,284 total).
3. `[shell]` Set `DATABASE_URL` in `.env` and run `pytest`. Expect two failures in `test_reports.py` (see Gotchas).
4. `[user]` Pick a cutover time when nobody is using the app.

## 4. Pickup by agent

| Agent | Can do from here | Read first | Blocked on / needs the user for |
|---|---|---|---|
| Claude Code | All of 1 to 3 | `scripts/import.py`, section 9 | Cutover time |
| Codex | All of 1 to 3 | `scripts/import.py`, section 9 | Cutover time |
| Any chat model, no shell | Action 1 only, as a code change for someone to apply | `scripts/import.py` | Running anything |

## 5. Dependencies

| Need | Kind | How to get it |
|---|---|---|
| Docker | tool | Already installed on this machine |
| Postgres password | credential | `POSTGRES_PASSWORD` in `.env` (not committed) |

## 6. Reconnect

- **Repos and branches:** `~/projects/myapp`, branch `postgres-move`, last commit `e4f5a6b`.
- **Where it runs:** container `myapp-db` on port 5432. Check with `docker ps` and `docker logs myapp-db`.
- **Commands that worked:** `docker compose up -d db`, `psql "$DATABASE_URL" -c '\dt'`, `python scripts/import.py`.

## 7. How it works

The app talks to the database only through SQLAlchemy, so switching is mostly a connection string. The import script reads each CSV and inserts in dependency order (`users`, `rooms`, `chores`, `completions`) so foreign keys hold.

## 8. Decisions, don't re-litigate

- Postgres in Docker, not installed on the host: easier to remove and back up.
- Export through CSV, not a direct SQLite-to-Postgres tool: the data is small and CSV is easy to check by eye.
- Keep SQLite as a fallback for a week after cutover.

## 9. Gotchas and dead ends

- `chores.due` is stored as `MM/DD/YYYY` text in SQLite. Postgres rejects it as a date.
- `pgloader` was tried first and failed on the text dates the same way. Not worth retrying.
- `test_reports.py` has two tests that assume SQLite's loose typing; they need fixing, not skipping. `[unfiled]`

## 10. Open questions for the user

- When is a good cutover time?

## 11. Related

- None yet.

## Agent notes

### Claude Code
- `pytest -x -q` keeps output short.

### Codex
- Run the import script with `--dry-run` first; it prints counts without writing.
