---
name: appdeploy-optimize
description: Find and fix performance bottlenecks in an AppDeploy app's backend and frontend - full-table scans, truncated list reads, N+1 queries, unbatched db/storage writes, unbounded growth, orphaned records, polling and high-frequency crons. Use when the user asks to optimize, speed up, scale, reduce cost of, or review the performance of an app built on @appdeploy/sdk, or when an AppDeploy app gets slower or hits database quotas as data grows.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Edit
  - Write
metadata:
  author: appdeploy
  version: "1.0.0"
---

# AppDeploy Performance Optimization

Review an AppDeploy app for the data-access and request patterns that make it slow,
costly or silently wrong as its data grows, then fix them without losing existing data.

The issue catalog in [references/issue-catalog.md](references/issue-catalog.md) lists
the 17 issue types (C1-C17) found when reviewing real AppDeploy apps, with how to
detect each one, why it hurts, and the fix. Read it before starting the review.

## Facts about the SDK that drive every fix

- `db.list(table, { filter })` reads the rows first and then filters them. **A filter
  does not reduce cost: a filtered list is a scan of the table.**
- `db.list` returns **one page** (`items`, `nextToken`). Code that searches only the
  first page is treated as complete, but it silently misses every row after `limit`.
- `db.get(table, ids)`, `db.add/update/delete(table, items)` and every `storage.*`
  call take **arrays**: up to 500 elements and 1 MiB per call.
- `db.transact([...db.tx.*])` commits up to 100 actions atomically.
- `db.tx.update(table, [{ id, record, if }], { patch: true })` patches fields with an
  optimistic condition; `increment(n)` updates counters atomically.
- A record is limited to 256 KiB. Files belong in `storage`; serve them with `storage.url`.
- There is no secondary index. **A record you need to find by a value must be keyed
  by that value** (directly, or through a small lookup record).

Confirm details against `get_appdeploy_sdk_reference` (feature `database`, `storage`,
`realtime`, `cron`) before writing code. The reference is the contract.

## Workflow

### 1. Get the code

- If the app source is in the workspace, work on the local files.
- Otherwise use the AppDeploy tools from the `appdeploy` skill: `get_apps` to find the
  `app_id`, then `src_glob` (`backend/**`, `src/**`, `cron.json`), `src_grep` and
  `src_read` to read the deployed source.

### 2. Map the data model and the hot paths

Build a short inventory before judging anything:

- **Tables:** each table name (literal, or built like `` `orders_${businessId}` ``), how its
  ids are chosen, and which fields other code looks records up by.
- **Hot paths**, which run often, so their cost multiplies:
  - auth/middleware (`requireAuth`, membership or workspace resolution): runs on every request
  - `GET` routes behind dashboards, lists and pages
  - cron handlers, especially `*/5 * * * *` or more frequent (`cron.json`)
  - realtime/ws handlers and `notifySubscribers`-style helpers
  - frontend `setInterval` polling and `useEffect` loaders
- **Growth tables:** logs, visits, events, messages, notifications, audit, history.

### 3. Detect issues

Go through the catalog in order. Each entry has `rg` patterns to run over `backend/`
and `src/`. A grep hit is a candidate: **read the surrounding code before reporting it.**
Typical false positives:
- a bounded retry loop (`for (let attempt = 0; attempt < 3; …)`) is not an N+1
- an API call inside a per-item `onClick` handler is one call per click, not per item
- a paginated admin list that returns one page plus `nextToken` to the client is fine

### 4. Prioritize

Rank the confirmed findings by **frequency × growth**:
1. **Correctness first:** a truncated scan (C2) on data that can exceed one page returns
   wrong answers today or soon.
2. A scan or N+1 on a hot path (auth middleware, a frequent cron, a polled GET).
3. Scans of growth tables (C15).
4. Batching and latency fixes (C4-C6, C9, C10).
5. Hygiene (C7, C8, C11, C12, C16, C17). C13 matters only if the app really
   subscribes and notifies (`notifySubscribers` calls plus client subscriptions); otherwise it is latent.

Present the ranked list to the user, with file:line, the issue id, the impact and the
proposed fix, before making large changes. Small, local batching fixes can go straight in.

### 5. Fix safely

- **Never orphan existing data.** When a fix changes how records are keyed (new lookup
  table, per-parent table, new id scheme):
  1. Write the new shape alongside the old one, in the same `db.transact` as the main write.
  2. Read from the new shape first, falling back to the old scan while the backfill runs.
  3. Backfill once, with a resumable job: an admin route or a temporary cron that processes
     one page per run (`limit` ≤ 100) and stores its `nextToken` cursor in a record.
  4. Remove the fallback after the backfill reports completion.
- Keep conditional writes (`if:` guards) and transactions that the current code already uses.
- Batch to SDK limits: chunk arrays at 500 elements (100 actions for `db.transact`).
- Do not hide errors: never swallow `AppDatabaseQuotaExceeded` or silently retry it.
- Preserve API response shapes so the frontend keeps working. Add new bulk endpoints
  next to the old ones instead of changing them.

### 6. Deploy and verify

Use the `appdeploy` skill workflow: `deploy_app` with the changed files, then
`get_app_status` until the build is done. Re-run the step-3 greps to confirm the fixed
patterns are gone, and exercise the changed routes, including a backfill dry run.

### 7. Report

Summarize for the user:
- the issues fixed (id, file:line, before → after)
- the issues left, with the reason
- any backfill still running, and when it is safe to remove the fallback code

## Quick reference: the 17 issue types

| Id | Issue | Signal |
|---|---|---|
| C1 | Full-table scan for lookups | `db.list(...)` then `.find`/`.filter` on a field, or `db.list(t, { filter })`, or a helper that pages `nextToken` to the end |
| C2 | Truncated scan treated as complete | `db.list(t, { limit: N })` searched without following `nextToken` |
| C3 | Scan repeated per item | a `db.list` or read-all helper inside a `for` loop or `.map` |
| C4 | N+1 reads | `db.get(t, [oneId])` inside a loop |
| C5 | Non-batched writes | `db.add/update/delete(t, [oneItem])` inside a loop |
| C6 | Non-batched storage calls | `storage.read/write/url/delete([onePath])` inside a loop |
| C7 | Unconditioned read-modify-write | `db.get` then a full-record `db.update` with no `if:` / `patch` |
| C8 | Orphaned records / files | a parent deleted without its children or storage files |
| C9 | External/AI/notification calls in loops | `fetch`/`ai.*`/`email.*`/`notifications.send` per item |
| C10 | Client-side N+1 / paging everything | an `api.get/post` per item, or walking every page before render |
| C11 | Aggressive client polling | `setInterval(load, ≤15000)` |
| C12 | High-frequency crons | `cron.json` entries at `*/5` or faster doing scans; leftover QA/test crons |
| C13 | Realtime subscriptions template scan | `realtime-subscribers.ts` `listSubscriptions()` with `limit: 1000` |
| C14 | Files proxied through the backend as base64 | `FileReader`/`toDataURL` → JSON body → `storage.write` |
| C15 | Append-only tables that are also scanned | log/visit/message tables with adds, no deletes, and a scan |
| C16 | Unbounded array inside one record | `record: { items: [...old.items, x] }` |
| C17 | Large inline data in the backend bundle | backend source files of hundreds of KiB of data |

Detection commands, explanations and code fixes are in the catalog.
