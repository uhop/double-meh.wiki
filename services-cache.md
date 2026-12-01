# Cache

`io.cache` is an application-governed response cache for GET requests, attached and on by default. It is **not** an HTTP cache: it does not read `Cache-Control` or `max-age`. TTLs come from your call, the app decides what to store, and the app decides when to sweep.

```js
import io from 'double-meh';

const a = await io.get('https://example.com/users/42');
const b = await io.get('https://example.com/users/42');
// second call is served from the cache, no network request
```

## What is cacheable

`GET` and `QUERY`: the safe, idempotent reads, which are the only ones where sharing one stored
response is sound. A `QUERY` is keyed by its body as well as its URL, so two sets of criteria are
two entries; one whose body cannot be hashed — a stream, a `Blob`, `FormData` — is not cached
at all unless it states a [`variant`](key#saying-the-identity-yourself). `POST`, `PUT`, `PATCH`,
and `DELETE` are never cached, whatever options they carry.

## On by default, opting out

GETs are cached by default; `cache: false` opts a request out. Use `cache: {ttl}` (milliseconds) to override the default TTL, or `cache: true` to force caching for a request the default predicate excludes. Hard gates apply regardless: only GET is ever cached (`cache: true` on a POST does nothing), and `stream: true` or [`bust`](key) requests are never stored.

```js
await io.get('https://example.com/c'); // cached with the default TTL
await io.get('https://example.com/c', null, {cache: {ttl: 30_000}});
await io.get('https://example.com/c', null, {cache: false}); // straight to the network
```

`io.cache.theDefault` — a boolean or a predicate `(options) => boolean` — decides which requests are cached when they don't say. The shipped default is `options => !options.transport`: every GET on the default transport.

```js
io.cache.theDefault = options => String(options.url).startsWith('https://api.example.com/');
```

Coerce with `String()` rather than calling `options.url.startsWith` directly: the verbs normalize
`url` to a string, but `io.run` and `io.adopt` pass their options through untouched, so a predicate
can be handed a `URL` instance or an absent `url` and would throw on a bare method call.

## App-governed TTL

`io.cache.defaultTtl` is 5 minutes. Each entry stores an absolute `expiresAt`; a fresh entry is served directly, an expired one is refetched. Pass `ttl: Infinity` to keep an entry until you evict it, or `ttl: 0` to force a refetch every time.

```js
io.cache.defaultTtl = 60_000;
await io.get('https://example.com/t', null, {cache: {ttl: 0}}); // always refetched
```

## Server cache directives

The cache is application-governed, and the server gets a say only where it knows something the
application cannot.

**A positive freshness statement is knowledge**, so it is used: `max-age=3600`, or an `Expires` in
the future. A nightly total really does expire at midnight, and the server is the only party that
knows its own schedule. `io.cache.fromHeaders` is `true`; the precedence is

> explicit `cache: {ttl}` — the server's statement — `io.cache.defaultTtl`

so your decision beats the server's knowledge beats your guess. Turn it off wherever the headers
are wrong, by deployment or by pattern:

```js
io.cache.fromHeaders = false;
io.defaults('/legacy/', {cache: {fromHeaders: false}});
```

**A negative one is the absence of knowledge**, so it is ignored: `no-cache`, `must-revalidate`,
`max-age=0`. Those say "I have no idea when this changes", which is a statement about the server
rather than about the data, and your TTL is a better answer than a shrug. Most conservative
deployments stamp exactly these on endpoints that predate your client.

**`no-store` is honoured for what it can actually mean.** Confidentiality is policy and procedure,
not a header — the response is on the screen, and can be screenshotted or printed. What is real
is durability, so a `no-store` response is cached in a **volatile tier**: memory, whatever
`io.cache.storage` is set to, so it speeds the page up and dies with it. Reads, `remove`, `sweep`
and `clear` span both tiers, and `io.cache.volatile` is swappable if you want to cap it with
`memoryStorage({maxBytes})`.

**`Vary` belongs to the identity**, so it is obeyed. `Vary: *` means
"keyed on something you cannot see", which no cache can implement, so such a response is not
stored. Where you know that header is noise, or you handle variance yourself by clearing on a
language switch, say so:

```js
io.defaults('/api/', {cache: {vary: false}}); // one entry per URL; Vary: * cached anyway
```

Nothing sets a TTL from `max-age` on a response that also says `no-store`: the negative form wins,
and the entry is volatile with your default TTL.

## 304 revalidation

When a stale entry carries an `ETag` or `Last-Modified`, the next read attaches `If-None-Match` / `If-Modified-Since`. A `304 Not Modified` reuses the stored body, merges the 304's headers into the stored entry (all but `content-length`), and refreshes the entry's `expiresAt` — no re-download.

```js
await io.get('https://example.com/r', null, {cache: {ttl: 0}});
// stale entry with ETag "v1" → conditional request → 304 → cached body reused
const body = await io.get('https://example.com/r', null, {cache: {ttl: 0}});
```

Only `ok` (2xx) responses are ever stored; error responses pass straight through.

## Representations and `Vary`

Cache identity is representation-aware on both sides of the wire:

- **Request side** — the effective `Accept` extends the cache key (see [keys & URLs](key)), so a JSON read and a CSV read of the same URL are two entries that coexist; neither overwrites the other.
- **Response side** — when a response names selecting headers via `Vary` (say `Vary: Accept-Language`), the entry snapshots the request's values for them. A later read whose values differ is a **miss** and refetches (one variant per key: the new response replaces the old). `Vary: *` marks the response uncacheable — it is never stored.

```js
await io.get('/report'); // JSON entry
await io.get('/report', null, {accept: 'text/csv'}); // CSV entry — both cached
await io.get('/doc', null, {headers: {'accept-language': 'de'}});
// if the response says Vary: Accept-Language, an 'en' read refetches instead of serving German
```

## Invalidation with `remove`

`io.cache.remove(pattern)` evicts by:

- an exact URL string,
- a trailing-`*` prefix string,
- a `RegExp` tested against the stored key,
- a function `(key) => boolean`.

```js
await io.cache.remove('https://example.com/users/42'); // exact
await io.cache.remove('https://example.com/users/*'); // prefix
await io.cache.remove(/\/users\//); // RegExp on the key
await io.cache.remove(key => key.includes('draft')); // predicate
```

An exact URL owns all of its accept variants — removing it evicts the JSON and the CSV entry alike (`io.update`'s invalidation relies on this).

With the [invalidation channel](sw) installed, the string forms also propagate to other tabs (and a controlling service worker's shared tier); RegExp and predicate removals stay local.

## Clearing and sweeping

`io.cache.clear()` drops everything. `io.cache.sweep()` deletes only expired entries — it is **app-called**, nothing runs it for you, so call it on your own schedule (e.g. an interval or idle callback).

```js
await io.cache.clear();
await io.cache.sweep(); // purge entries past their expiresAt
```

Both finish what they start: a backend that refuses one entry does not stop the pass. `sweep()` and
`remove()` walk every key, then reject with an `AggregateError` naming each failure on `.errors`,
so a partial result is visible rather than silent.

## Swappable storage

The backend lives at `io.cache.storage`. In a browser it defaults to a ladder that resolves on first use — IndexedDB, then the Cache API, then `sessionStorage`, then memory — and outside a browser it is memory. `io.cache.backend` names the rung that won once one has, and a `cache-backend` [event](events) announces it. Any object implementing `get / set / delete / clear / keys` (sync or async) can replace the whole thing. Because the default is origin-scoped, every instance in a page shares it. For the full set and the rules, see [Storage backends](storage).

```js
import {fsStorage} from 'double-meh/storage/fs.js';

io.cache.storage = fsStorage({name: 'my-app'}); // survives runs, shared across processes
```

## When the store will not take it

A cache that cannot store something is not the application's problem: the response is already in the
caller's hands, so `io.get` resolves normally and the entry is dropped. What happens first is a
recovery ladder, in order:

1. Bodies larger than **`io.cache.maxEntryBytes`** (default `Infinity`) are refused outright, before
   any write and without triggering eviction. A backend with a hard cap wants this set; otherwise an
   oversized response runs a full eviction pass on every request that asks for it.
2. On a quota failure, expired entries are swept and the write is retried once.
3. Still failing, entries are evicted **nearest-to-expiry first** until enough room is freed, and the
   write is retried once. A TTL cache knows when an entry dies, never when it was last read, so
   expiry order stands in for recency.
4. Otherwise the entry is dropped.

Every refusal emits `'cache-skip'` on the [event channel](events), whether or not anything was
retried, and an explicit [`io.cache.save`](#pre-populating-with-save) rejects — that write was
asked for, so the caller hears about it. A refusal rejects with `io.CacheFull`, whose `name` is
`'QuotaExceededError'`, the platform's own name for the condition, so a caller already branching
on it for IndexedDB or Web Storage handles this unchanged. A backend that failed for some cause
of its own is **not** rewrapped: its error propagates as itself, since a dead database handle is
not a full cache.

```js
io.on('cache-skip', ({key, bytes, reason, quota, usage, expired, evicted}) => {
  beacon('cache-skip', {key, bytes, reason, quota, usage, expired, evicted});
});
```

The event's `reason` is `'too-large'`, `'quota'`, or `'error'`; `io.CacheFull.reason` is only ever
the first two, because the third is the backend's own error. `quota` and `usage` come from `navigator.storage.estimate()`, and are
absent when it is not there — which is not an edge case: measured 2026-09-19, WebKitGTK ships no
`navigator.storage` at all, so a beacon must treat both as optional rather than assume a number. `partial` counts entries
a recovery pass could not remove.

Quota failures are recognized across backends by shape: a `QuotaExceededError` (or Firefox's
`NS_ERROR_DOM_QUOTA_REACHED`, or the legacy `DOMException` code `22`) from Web Storage, IndexedDB,
the Cache API or OPFS, `ENOSPC` from the filesystem, and `SQLITE_FULL` from SQLite. A custom backend
that throws one of those gets the ladder for free.

## Pre-populating with `save`

`io.cache.save(target, response, ttl?)` stores a response directly. An adopted GET is stored by the cache service on its way through the pipeline, as an ordinary call's is, so it is durable past its in-flight window and later reads hit without a network call. While the hand-over is pending the cache does not look up: a fresh entry never answers in place of the newer handed-over response.

An adopted envelope resolves once its storage write is done, as an ordinary call's does. When ordering matters (a test asserting the very next GET hits the cache), `io.cache.idle()` awaits all outstanding writes, including a hand-over whose save has not begun: `io.adopt` registers its whole chain through `io.cache.watch`, so an adoption cannot land after a `clear()` that followed an `idle()`.

```js
await io.adopt('https://example.com/cf', json({from: 'prefetch'}));
await io.cache.idle(); // storage write landed
const data = await io.get('https://example.com/cf'); // no network
```

## Attaching

The main entry attaches the cache for you. `io.cache.detach()` removes the service; `io.cache.attach()` reinstalls it. Both maintain `io.cache.isActive` and return `io` for chaining.

```js
io.cache.detach();
io.cache.attach();
```

## See also

- [Core API](Core-API)
- [Storage backends](storage)
- [Track](services-track)
- [Retry](services-retry)
- [Mock](services-mock)
- [Streaming](Concepts%3A-streaming)
