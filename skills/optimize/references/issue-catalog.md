# AppDeploy performance issue catalog

Each entry gives:
- **Detect:** `rg` commands to run from the app root
- **Why it hurts**
- **Fix:** with code

Grep hits are candidates; read the code before reporting one. The ids match the
quick-reference table in `SKILL.md`.

Most common in real apps, in order: C1, C2, C10, C14, C7, C5, then C4, C9, C12, C8,
C3, C15, C11, C6, C16, C17. (C13 is present in many apps but usually unused.)

---

## C1 · Full-table scan for lookups

**Detect**
```bash
rg -n "db\.list[^(]*\([^)]*filter\s*:" backend/
rg -n -U "=\s*await\s+db\.list[\s\S]{0,400}?\.(find|filter|some)\(" backend/
rg -n -U "do\s*\{[\s\S]{0,400}?db\.list[\s\S]{0,400}?\}\s*while\s*\(\s*\w*[Tt]oken" backend/   # read-all helpers
```
Then find the callers of each read-all helper (`listAll`, `allRows`, `scan`, `aggregate`, …).

**Why it hurts:** `db.list` with `filter` still reads every row. Finding one user by
email, the orders of one customer, or the members of one org this way costs O(table)
on every call, and it is usually on a hot path (auth middleware, dashboards).

**Fix:** pick one, in order of preference.
1. **Key the record by the lookup value:**
   ```ts
   // before: const { items } = await db.list('workspaces', { filter: { owner_email: email }, limit: 100 });
   const [ws] = await db.get<Workspace>('workspaces_by_owner_email', [email.toLowerCase()]);
   ```
2. **Lookup record next to the main record**, written in the same transaction:
   ```ts
   await db.transact([
     db.tx.add('workspaces', [workspace]),
     db.tx.add('workspace_by_email', [{ id: email.toLowerCase(), workspaceId: workspace.id }]),
   ]);
   ```
3. **Per-parent tables** for one-to-many data, so a list reads only that parent's rows:
   ```ts
   const table = `orders_${safe(businessId)}`;   // safe(): table-name-safe characters only
   const page = await db.list<Order>(table, { limit: 50, nextToken });
   ```
4. **Maintained aggregates** instead of counting or summing on read: keep a `stats`
   record and `increment()` it in the same transaction as the write.

Migrate existing data with the dual-write → fallback read → backfill → remove-fallback
sequence in `SKILL.md`, step 5.

---

## C2 · Truncated scan treated as complete

**Detect:** C1 hits where `db.list(..., { limit: N })` is searched or filtered and
`nextToken` is never checked:
```bash
rg -n "db\.list[^;]*limit\s*:\s*\d+" backend/ | rg -v nextToken
```

**Why it hurts:** this is a correctness bug. Once the table has more than `N` rows,
lookups return "not found", reminders skip users, and notifications skip subscribers,
with no error.

**Fix:** apply C1. If a scan must stay for now, either page to the end in bounded
chunks or fail loudly:
```ts
const page = await db.list<T>(table, { limit: 500 });
if (page.nextToken) throw new Error(`${table} exceeds one page; lookup needs a keyed index`);
```

---

## C3 · Scan repeated per item

**Detect:** a `db.list` or a read-all helper inside a `for`/`while` loop, `.map`, `.forEach`
or `Promise.all(items.map(...))`.
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,300}?(db\.list|listAll|allRows|readAll)\(" backend/
```

**Why it hurts:** O(items × table). A cron that closes 20 items and re-lists a
500-row table for each one reads 10,000 rows.

**Fix:** hoist the read out of the loop and index it once:
```ts
const all = await readAllApplications();               // once
const byCall = new Map<string, Application[]>();
for (const a of all) byCall.set(a.callId, [...(byCall.get(a.callId) ?? []), a]);
for (const call of closed) notify(byCall.get(call.id) ?? []);
```
Better still, make the inner read keyed (C1), e.g. `applications_${callId}`.

---

## C4 · N+1 reads

**Detect**
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,200}?db\.get[^(]*\([^,]+,\s*\[[^\],]+\]" backend/
```
Ignore bounded retry loops (`attempt < 3`).

**Why it hurts:** one round trip per item, often awaited one after another, so latency
grows linearly with the number of items.

**Fix**
```ts
const ids = [...new Set(lines.map(l => l.productId))];
const products = await db.get<Product>('products', ids);     // ≤ 500 ids per call; chunk above
const byId = new Map(ids.map((id, i) => [id, products[i]]));  // results come back in id order
```

---

## C5 · Non-batched writes

**Detect**
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,200}?db(\.tx)?\.(add|update|delete)[^(]*\([^,]+,\s*\[\s*[\{\w][^\]]*\]" backend/
```

**Why it hurts:** N requests instead of 1; under quota limits it also fails halfway through.

**Fix**
```ts
await db.update('workspaces', expired.map(w => ({ id: w.id, record: { ...w, plan: 'Free' } })));
// atomic: one transaction of ≤ 100 actions
await db.transact(expired.map(w => db.tx.update('workspaces', [{ id: w.id, record: { plan: 'Free' } }], { patch: true })));
```
Chunk arrays at 500 elements (100 actions per `db.transact`).

---

## C6 · Non-batched storage calls

**Detect**
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,200}?storage\.(read|write|url|delete)\(\s*\[[^\],]+\]\s*\)" backend/
```

**Fix:** every storage call takes an array:
```ts
const urls = await storage.url(rows.map(r => r.path));     // one call
```

---

## C7 · Unconditioned read-modify-write

**Detect:** `db.get(t, [id])` followed within a few lines by `db.update(t, [{ id, record: {...old, …} }])`
with no `if:` and no `{ patch: true }`.

**Why it hurts:** an extra read on every write, and concurrent writers overwrite each
other (lost updates on counters, status and settings).

**Fix**
```ts
// field change: patch only what changes
await db.tx.update('tickets', [{ id, record: { status: 'closed' } }], { patch: true });
// counter: atomic
await db.tx.update('stats', [{ id: 'daily', record: { views: increment(1) } }], { patch: true });
// invariant: optimistic guard, retry a bounded number of times on false
const [ok] = await db.tx.update('docs', [{ id, record: next, if: { revision: cur.revision } }], { patch: true });
```

---

## C8 · Orphaned records / files

**Detect**
- delete routes: `rg -n "db(\.tx)?\.delete\(" backend/`. For each parent table,
  check whether child tables that store `<parent>Id` are cleaned up too.
- `rg -n "storage\.write" backend/` with no matching `storage\.delete`

**Why it hurts:** child rows and files accumulate, scans (C1/C15) get slower, and
storage cost grows.

**Fix:** delete the children in the same `db.transact` as the parent, or at least
in the same handler, and `storage.delete(paths)` the files the record references.
With per-parent tables (C1, option 3), delete the child table's rows in pages.

---

## C9 · External / AI / notification calls in loops

**Detect**
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,300}?(fetch\(|ai\.\w+\(|email\.\w+\(|notifications\.send\()" backend/
```

**Fix**
- `notifications.send({ userIds: [...all], ... })` once, instead of once per user.
- External APIs: call bulk endpoints where they exist; otherwise bound the
  concurrency (e.g. 5 at a time), set a timeout (`AbortSignal.timeout(10_000)`), and
  cache the results in a keyed record.
- `ai.*`: cache by input hash in a keyed table and skip the call on a cache hit.

---

## C10 · Client-side N+1 / paging everything

**Detect**
```bash
rg -n -U "(for\s*\(|\.map\(|\.forEach\()[\s\S]{0,200}?api\.(get|post|put|patch|delete)\(" src/
rg -n -U "do\s*\{[\s\S]{0,300}?api\.get[\s\S]{0,300}?\}\s*while\s*\(\s*\w*([Tt]oken|cursor)" src/
```
Skip calls that live in a per-item `onClick` handler.

**Fix:** add bulk endpoints (`POST /api/items/bulk` with an `ids` array, or one
endpoint that returns the joined view) and render the first page with
"load more" instead of fetching every page before rendering.

---

## C11 · Aggressive client polling

**Detect**
```bash
rg -n "setInterval\([^,]+,\s*\d{1,5}\)" src/
```

**Fix:** push updates with the `realtime` feature (`ws.send`) and subscribe in
the client. If polling stays, pause it while `document.hidden`, back off (e.g.
5s → 60s), and poll a cheap "version/updatedAt" endpoint before reloading data.

---

## C12 · High-frequency crons

**Detect:** `cron.json` entries with `*/1`-`*/5` minutes or `* * * * *`. Read each
handler and check for scans (C1-C3). Look for QA/test/diagnostic handlers left enabled.

**Fix:** do the work at write time (the request that creates the due item), or keep a
due-items table keyed by time bucket (`due_2026-12-01T10`) so the cron reads one small
bucket. Lengthen intervals where the product allows it, and remove test crons.

---

## C13 · Realtime subscriptions template scan

**Detect**
```bash
rg -n "listSubscriptions|entity_subscriptions" backend/
```
The generated `backend/realtime-subscribers.ts` lists `entity_subscriptions` with
`limit: 1000` and filters in memory in `notifySubscribers`, `removeSubscriptions` and
`removeSubscriptionsByConnection`.

**Why it hurts:** every notify scans the table, and past 1000 rows (stale connections
accumulate) subscribers stop receiving updates, silently. Many apps carry this file without
ever subscribing anyone. Fix it when the app calls `notifySubscribers` and clients subscribe.

**Fix:** key the subscriptions by entity, plus a per-connection index for cleanup:
```ts
const entityTable = (type: string, id: string) => `subs_${safe(type)}_${safe(id)}`;
const CONN = 'subs_by_connection';

export async function addSubscription(type: string, id: string, connectionId: string) {
  const [conn] = await db.get<{ keys: string[] }>(CONN, [connectionId]);
  const key = `${type}:${id}`;
  await db.transact([
    db.tx.update(entityTable(type, id), [{ id: connectionId, record: { createdAt: Date.now() } }]),
    db.tx.update(CONN, [{ id: connectionId, record: { keys: [...new Set([...(conn?.keys ?? []), key])] } }]),
  ]);
}

export async function notifySubscribers(type: string, id: string, payload: unknown, exclude?: string) {
  const ids: string[] = [];
  let nextToken: string | undefined;
  do {                                     // reads only this entity's subscribers
    const page = await db.list(entityTable(type, id), { limit: 500, nextToken, appdeploy_system_id: true });
    ids.push(...page.items.map(s => s.__appdeploy_ddb_id).filter(c => c !== exclude));
    nextToken = page.nextToken;
  } while (nextToken);
  if (ids.length) await ws.send(ids, { v: 1, type: 'entity.update', payload: { entity_type: type, entity_id: id, data: payload } });
}

export async function removeSubscriptionsByConnection(connectionId: string) {
  const [conn] = await db.get<{ keys: string[] }>(CONN, [connectionId]);
  for (const key of conn?.keys ?? []) {
    const [type, id] = key.split(':');
    await db.delete(entityTable(type, id), [connectionId]);
  }
  await db.delete(CONN, [connectionId]);
}
```
Also call `removeSubscriptionsByConnection` when a single-connection `ws.send` returns `gone: true`.

---

## C14 · Files proxied through the backend as base64

**Detect**
```bash
rg -n "readAsDataURL|toDataURL\(|btoa\(" src/
rg -n -U "storage\.write\([\s\S]{0,300}?base64" backend/
rg -n "base64|dataUrl|data:image" backend/ | rg "db(\.tx)?\.(add|update)"   # worst case: in the db
```

**Why it hurts:** base64 is 33% larger, large bodies hit request-size and memory
limits (apps end up chunking uploads), and base64 stored in records bloats every list.

**Fix**
- Resize and compress in the browser before upload: images to ≤ 1600 px on the long
  side and ≤ 2 MP, JPEG/WebP at quality ~0.8.
- Upload once, store only the `path` in the record, and serve the file with
  `storage.url([...paths])` (batched, C6). Never return file content inside JSON lists.
- Never store base64 content in a `db` record. Move it to `storage` and keep the path.

---

## C15 · Append-only tables that are also scanned

**Detect:** tables named like `*log*`, `*visit*`, `*event*`, `*message*`,
`*notification*`, `*audit*`, `*history*` that have `db.add` but no `db.delete`
anywhere, and that appear in a C1/C2 scan.

**Why it hurts:** the scan gets a little slower every day, forever.

**Fix:** partition by time or parent (`visits_2026_12`, `messages_${threadId}`) so
reads touch one partition, keep rollup counters for dashboards (`increment()`), and
add retention: a daily cron that deletes, in pages, the partitions older than N days.

---

## C16 · Unbounded array inside one record

**Detect**
```bash
rg -n -U "db(\.tx)?\.update\([\s\S]{0,300}?\[\s*\.\.\.\s*[\w.?]+" backend/
```

**Why it hurts:** the record grows toward the 256 KiB item limit, the whole record is
rewritten on every append, and concurrent appends overwrite each other.

**Fix:** one row per element in a per-parent table (`calendar_${userId}` with one row
per event), plus a small summary record if you need counts.

---

## C17 · Large inline data in the backend bundle

**Detect**
```bash
find backend -type f -size +300k
```

**Fix:** move static content (catalogs, long texts, encoded assets) to `storage`
(read on demand, cache in memory per instance) or to the frontend's `public/`.
