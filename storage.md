# Storage backends

[`io.cache`](services-cache) reads and writes entries through a swappable storage interface — `get / set / delete / clear / keys`, sync or async. The TTL, revalidation, and invalidation logic is backend-agnostic; the backend only stores bytes. Seven backends ship under `double-meh/storage/`:

| Backend     | Import                              | Platform         | Persistence                                           |
| ----------- | ----------------------------------- | ---------------- | ----------------------------------------------------- |
| memory      | `double-meh/storage/memory.js`      | everywhere       | none — per instance; the default outside a browser    |
| filesystem  | `double-meh/storage/fs.js`          | Node, Bun, Deno  | survives runs; shared across processes                |
| SQLite      | `double-meh/storage/sqlite.js`      | Node ≥ 22.5, Bun | survives runs; many small entries, concurrent writers |
| Cache API   | `double-meh/storage/cache-api.js`   | browsers, Deno   | survives reloads                                      |
| IndexedDB   | `double-meh/storage/indexed-db.js`  | browsers         | survives reloads                                      |
| Web Storage | `double-meh/storage/web-storage.js` | browsers, Deno   | the tab, or the origin with `localStorage`            |
| OPFS        | `double-meh/storage/opfs.js`        | browsers         | survives reloads; large bodies                        |

**The default is a ladder, not a single backend.** In a browser `io.cache.storage` resolves, on
first use, to the first of IndexedDB, the Cache API, and `sessionStorage` that survives a real
write-read-list-delete, falling back to memory. Everywhere else it is memory. For what that
implies, see [The default ladder](#the-default-ladder).

Swap one in by assigning `io.cache.storage`:

```js
import io from 'double-meh';
import {fsStorage} from 'double-meh/storage/fs.js';

io.cache.storage = fsStorage({name: 'my-app'});
```

## The default ladder

`io.cache.storage` starts as `autoStorage(defaultCandidates)`. The order is settled by the
2026-09-19 browser benchmark: IndexedDB leads every question, the Cache API trails it by two to
three times, and Web Storage flips with body size. OPFS is left out, having come last on all five
— `keys()` over 200 entries cost 162 ms against IndexedDB's 955 µs, and `sweep`, `remove`, and
eviction all route through `keys()`.

```js
import {defaultCandidates} from 'double-meh/storage/candidates.js';
// [indexedDb, cacheApi, sessionStorage, memory], each loaded on demand
```

Four things follow from it.

**It is lazy and it reports its choice.** Nothing is probed until the first cached request, so a
page that never caches never opens a store. When the ladder settles it sets `io.cache.backend` to
the rung's name and emits a `cache-backend` [event](events) carrying `{backend, index, storage}`.
Read the property after the fact; listen for the event to catch it as it happens, registering the listener before the first cached request — a code-forward `setup`
callback is early enough. An application that expects persistence and lands on memory instead has
a cold cache and no other symptom, which is what these two exist to prevent.

**Each rung reads its API off `window`, which is the gate as well as the accessor.** No CLI
runtime defines `window`, and a worker has `self` instead, so `window.indexedDB` and its siblings
are absent exactly where they should be. A bare `typeof indexedDB` check would not do it: Node
exposes a process-global `sessionStorage` and Deno exposes `caches`, either of which would hand a
CLI a store that every instance in the process shares. Outside a browser page the ladder is
memory alone, a worker included; set `io.cache.storage` explicitly there.

**Every instance in a page shares the store.** The rungs are origin-scoped and named
`double-meh`, which is what lets the cache survive a navigation, and it means `io.create()`
instances see each other's entries. Where two instances must not, give one its own `name` or its
own backend.

**The list is a starting point, not a fixture.** Pass your own order to `autoStorage` to change
it; see [Picking one at runtime](#picking-one-at-runtime).

## memory

A plain `Map` behind the interface, and the last rung of the default ladder. Zero setup, zero persistence — the right fit for a
long-running service and intra-run dedup.

```js
import {memoryStorage} from 'double-meh/storage/memory.js';

io.cache.storage = memoryStorage(); // unbounded
io.cache.storage = memoryStorage({maxBytes: 64 * 1024 * 1024}); // bounded, evicting as it fills
```

**It is unbounded by default, which is a leak wherever the process is long-lived** — a CLI daemon, a
page that never navigates, or the last rung of a [ladder](#picking-one-at-runtime) that quietly
caught every request. Set `maxBytes` and it drops the least recently used entries to make room; a
read counts as use, so a hot entry survives a cold one. An entry larger than the cap is refused with
a `QuotaExceededError`, which the cache recognizes and reports rather than evicting the whole store
for something that could never fit. `storage.bytes` reports the current total, counting bodies and
not metadata.

Eviction here is least-recently-used, unlike the cache's own quota ladder, which evicts
nearest-to-expiry. The difference is what each one can see cheaply: a `Map` iterates in insertion
order, so re-inserting on read makes LRU free, while a general backend has no access timestamp to
sort by.

## filesystem

One file per entry in the **OS cache directory** — `$XDG_CACHE_HOME` / `~/.cache` on Linux, `~/Library/Caches` on macOS, `%LOCALAPPDATA%` on Windows — namespaced by `name`. Filenames are SHA-256 hashes of the cache key; each file is a JSON metadata line followed by the raw body bytes. Writes go to a temp file and are renamed into place, so concurrent processes never observe a torn entry. Corrupt or foreign files degrade to a cache miss.

```js
import {fsStorage} from 'double-meh/storage/fs.js';

io.cache.storage = fsStorage({name: 'my-app'}); // <OS cache dir>/my-app/
io.cache.storage = fsStorage({directory: '/tmp/scratch-cache'}); // explicit location
```

Options: `name` (app namespace inside the OS cache dir, default `'double-meh'`) or `directory` (explicit path, overrides `name`). The resolved path is exposed as `storage.directory`.

## SQLite

An optional backend for heavy use: many small entries, concurrent writers, transactional atomicity. It is **feature-detected** — `bun:sqlite` on Bun, `node:sqlite` on Node (≥ 22.5) — and deliberately **not supported on Deno**, which ships no built-in driver: a dependency would leave the zero-dependency path. The factory is async because the driver import is.

```js
import {sqliteStorage} from 'double-meh/storage/sqlite.js';

io.cache.storage = await sqliteStorage({name: 'my-app'}); // <OS cache dir>/my-app/cache.sqlite
io.cache.storage = await sqliteStorage({database: ':memory:'}); // explicit database
```

Options: `name` (as above) or `database` (a file path or `':memory:'`). The storage object adds `close()` and exposes the resolved path as `storage.database`.

## Cache API

The browser backend: entries persist in `caches.open(name)` and survive reloads, so a returning user starts warm. Entry metadata rides as synthetic `x-io-*` headers on the stored `Response` (stripped on read). Requires a secure context (HTTPS or localhost).

```js
import {cacheApiStorage} from 'double-meh/storage/cache-api.js';

io.cache.storage = cacheApiStorage({name: 'my-app'});
```

Deno also ships the Cache API, but without `cache.keys()` — `keys`, `sweep`, and prefix eviction need a browser there; exact `get`/`set`/`remove` work everywhere.

Freshness on reload is a recipe, not built-in behavior: to let a full reload clear the app cache, call `caches.delete('my-app')` (optionally gated on a real reload via the Navigation Timing API), or scope it with prefix eviction.

## IndexedDB

The other browser backend, and the only one that stores an entry with no encoding at all. Structured
clone carries the whole record as it stands: the `ArrayBuffer` body byte for byte, `expiresAt` as
`Infinity` with no sentinel, the headers array, and a `vary` that distinguishes `null` from absent.
The Cache API backend has to smuggle that metadata through synthetic `x-io-*` headers on a stored
`Response`; here there is nothing to smuggle.

```js
import {indexedDbStorage} from 'double-meh/storage/indexed-db.js';

io.cache.storage = indexedDbStorage({name: 'my-app'});
```

The database is the namespace, so `clear()` is scoped to it and two names never see each other.
`keys()` is a single `getAllKeys()` rather than a walk over stored records. Options: `name` (the
database name, default `'double-meh'`).

Quota is the origin's storage pool, shared with the Cache API, rather than Web Storage's few
megabytes. Support is old everywhere that matters — Chrome 23, Firefox 10, Safari 8 — and it works
in workers and service workers.

## Web Storage

`sessionStorage` by default, `localStorage` when you pass it — the parity backend for apps coming
from `heya-io`, and the one to choose when a cache should die with the tab.

```js
import {webStorage} from 'double-meh/storage/web-storage.js';

io.cache.storage = webStorage({name: 'my-app'}); // sessionStorage
io.cache.storage = webStorage({store: localStorage, name: 'my-app'}); // outlives the tab
```

It is also the only backend with no container of its own, so `name` becomes a **key prefix**
(`my-app:<cache key>`). `clear()` and `keys()` filter on it and touch nothing else in the store —
`store.clear()` would wipe the whole origin, the application's own auth token included, which is the
one trap worth naming. Keys are snapshotted before removal, because removing during an index walk
shifts every later index.

Web Storage holds strings, so an entry is JSON with the body base64-encoded and `expiresAt: Infinity`
written as `null`, the same sentinel the filesystem backend uses. Each record carries a version and
an encoding tag, and anything that fails to parse, or announces a format this build does not know,
degrades to a cache miss rather than an error.

Two consequences worth planning for. Base64 costs about a third more than the raw bytes (1.33
characters per byte), and the quota is roughly 5 MB per origin, shared with everything else the page
stores — so this is a small cache, and `io.cache.maxEntryBytes` is worth setting alongside it. Reads
and writes are synchronous and block the main thread, so large bodies belong in the Cache API or
IndexedDB instead.

Base64 is the right encoding here, measured rather than assumed (2026-09-19). Quota is charged by
character for any string whose code units are all `U+00FF` or below, on both engines tested: Chromium
counts UTF-16 units throughout, while WebKit charges one unit per character until a code point above
`U+00FF` widens its internal string, at which point the cost doubles. Both base64 and a raw latin1
binary string stay under that threshold, so the comparison is purely characters per byte — and a
latin1 body, at 1.00, would beat base64's 1.33 by a third. It does not, because the entry is stored
as one JSON document and `JSON.stringify` escapes every byte below `0x20` to six characters, which
takes latin1 to 1.56 per byte. Storing the body under its own key, outside the JSON, would recover
the 33%, at the cost of two keys per entry and a window where a write is half-applied.

## OPFS

The origin private file system: one file per entry in a private directory, framed exactly as the
filesystem backend frames its own — a JSON metadata line, then the raw body bytes. It stores bytes,
so nothing is encoded and `expiresAt: Infinity` uses the same `null` sentinel, and the quota is the
origin's storage pool rather than Web Storage's few megabytes. That makes it the backend for large
bodies.

```js
import {opfsStorage} from 'double-meh/storage/opfs.js';

io.cache.storage = opfsStorage({name: 'my-app'}); // a private directory of that name
```

Writes stage into a swap file and apply on `close()`, so an interrupted write leaves the previous
entry whole rather than a truncated one — the atomicity the filesystem backend hand-rolls with a
temporary file and a rename. Filenames are SHA-256 hashes of the cache key, and the key is re-read
from the metadata on the way out, so a foreign or colliding file degrades to a miss.

Two things to weigh against [IndexedDB](#indexeddb). **`keys()` has to open every entry**, because
the key lives inside the file, where IndexedDB answers with one `getAllKeys()` — so `sweep()`,
`remove()` and the cache's own eviction pass cost more here as the entry count grows. Measured at
200 entries on Chromium: **162 ms against IndexedDB's 955 µs**, a factor of 170, and it grows with
the store. This is the backend's defining weakness, not a detail. And **it is missing entirely on engines that are otherwise current**. Measured 2026-09-19 on
WebKitGTK (Epiphany, `AppleWebKit/605.1.15`): `navigator.storage` is undefined, so there is no
`getDirectory` on the main thread or in a worker, while the Cache API, IndexedDB and Web Storage
all read and write normally on the same engine. Where OPFS does exist, the main-thread write path
is still young — `createWritable()` is Chrome 86 and Firefox 111 but Safari 26 (September 2025) —
and the read side plus the worker-only `createSyncAccessHandle()` go back to Safari 15.2. So
**always feature-detect `navigator.storage?.getDirectory` before choosing this backend**, and never
infer support from a version string: WebKitGTK reports `Version/60.5`, which maps to no Safari
release.

## Picking one at runtime

Support is not something to infer from a version string. `autoStorage` takes candidate factories in
your order of preference, tries each one with a real write-read-list-delete, and keeps the first that
survives.

```js
import io from 'double-meh';
import {autoStorage} from 'double-meh/storage/auto.js';
import {indexedDbStorage} from 'double-meh/storage/indexed-db.js';
import {cacheApiStorage} from 'double-meh/storage/cache-api.js';
import {webStorage} from 'double-meh/storage/web-storage.js';
import {memoryStorage} from 'double-meh/storage/memory.js';

io.cache.storage = autoStorage(
  [
    () => indexedDbStorage({name: 'my-app'}),
    () => cacheApiStorage({name: 'my-app'}),
    () => webStorage({name: 'my-app'}),
    memoryStorage
  ],
  {onPick: (storage, index) => console.info('cache backend', index)}
);
```

That order is a recommendation, not a rule — it is your array, so reorder it. It is also measured
(Chromium 151, 2026-09-19, `bench/` in this repository; median per operation):

| backend     | set 2 KB | set 64 KB | get 2 KB | get 64 KB | `keys()` over 200 |
| ----------- | -------- | --------- | -------- | --------- | ----------------- |
| memory      | 0.9 µs   | 3.6 µs    | 0.1 µs   | 0.1 µs    | 0.7 µs            |
| web-storage | 25.9 µs  | 1.27 ms   | 160 µs   | 4.83 ms   | 28.8 µs           |
| indexed-db  | 279 µs   | 408 µs    | 133 µs   | 202 µs    | 955 µs            |
| cache-api   | 664 µs   | 1.16 ms   | 368 µs   | 440 µs    | 2.40 ms           |
| opfs        | 1.90 ms  | 2.79 ms   | 730 µs   | 852 µs    | **162 ms**        |

**IndexedDB is the fastest persistent backend on every question**, which is why it leads. The Cache
API is consistently two to three times behind it, which makes it the second rung rather than the
first. **Web Storage flips with body size**: second only to memory at 2 KB and for `keys()`, and
24× slower than IndexedDB on a 64 KB read, because every body is base64 and every access is
synchronous — so it belongs late in the list and paired with `io.cache.maxEntryBytes`.

**Do not lead with OPFS.** It is last on all five questions, and `keys()` over 200 entries takes
**162 ms** against IndexedDB's 955 µs — 170× — because it opens every file to recover the key it
stores inside. `sweep()`, `remove()` and the cache's own eviction pass all go through `keys()`.
Add `() => opfsStorage({name: 'my-app'})` where large bodies matter, behind the others; and note
that WebKitGTK has no `navigator.storage` at all, so the rung is skipped there regardless.

The module imports no backend of its own, so you ship only the ones you list.

**Why a trial write rather than a feature check.** Presence is not availability. Safari's private
mode has thrown on a `localStorage` that is plainly there; Deno ships a Cache API with no `keys()`,
which `sweep()` and `remove()` both need; a factory can throw outright when a global is missing. The
probe writes an entry under a key beginning with a tab — which no real cache key can, since those are
always `<METHOD> <url>` — then reads it, lists, and deletes it, and any failure moves to the next
rung.

Selection is lazy and runs once, on the first cache operation, so a page that never hits the cache
never pays for it. `chosen()` resolves to the winner and `onPick` reports it, because a cache that
quietly settles for memory is indistinguishable from one that is working. **If nothing works it
throws** rather than degrading silently, so end the list with `memoryStorage` when you want a
guaranteed rung.

## Writing your own

Any object with the five methods works; each may return a value or a promise:

```js
io.cache.storage = {
  get: key => myStore.read(key), // CacheEntry | undefined
  set: (key, entry) => myStore.write(key, entry),
  delete: key => myStore.drop(key),
  clear: () => myStore.reset(),
  keys: () => myStore.list() // string[]
};
```

`clear()` finishes what it starts and rejects with an `AggregateError` when some entries could not
be removed, so a partial wipe is visible; the built-in filesystem backend does this.

Let a full store's error out of `set` rather than swallowing it — a `QuotaExceededError`, an
`ENOSPC`, or a `SQLITE_FULL` is recognized by the cache, which then sweeps, evicts and retries
before giving up (see [Cache § When the store will not take it](services-cache)). A backend that
silently drops entries gets none of that.

An entry is `{status, statusText, headers, body, etag?, lastModified?, expiresAt, vary?}` — `headers` as an array of pairs, `body` an `ArrayBuffer`, `expiresAt` an absolute timestamp (`Infinity` = never expires), and `vary` an optional selecting-header snapshot (see [Cache § Representations and Vary](services-cache)) that must round-trip as stored. Keep `etag` / `lastModified` mirrored in `headers` (the built-in entries always are — both fields are derived from them).

## See also

- [Cache](services-cache)
- [Core API](Core-API)
- [Cookbook: caching](Cookbook%3A-caching)
