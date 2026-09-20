# Cookbook: Caching

double-meh ships an in-memory GET cache that is **on by default** — plain GETs are stored and served from memory, and `cache: false` opts a request out. It also revalidates stale entries with ETags, so a `304 Not Modified` reuses the cached body for free.

## Attach and detach

The cache is already attached when you `import io from 'double-meh'`. Call `attach()` / `detach()` only to toggle it globally.

```js
import io from 'double-meh';

io.cache.attach(); // no-op by default; the cache is already on
io.cache.detach(); // turn caching off process-wide
```

## GETs are cached by default

A plain GET stores the response and serves later identical GETs from memory (default TTL is 5 minutes, `io.cache.defaultTtl`) — no option needed. Only GETs are ever cached — `cache: true` on a write does nothing — and streamed (`stream: true`) or cache-busted (`bust`) requests are never stored.

```js
const a = await io.get('https://api.example.com/config');
const b = await io.get('https://api.example.com/config');
// second call is served from the cache — no network request
```

## Set a TTL

Pass an object to control freshness. `{ttl: 0}` stores the entry but forces revalidation on the next read; a large TTL keeps a rarely-changing resource around.

```js
await io.get('https://api.example.com/countries', null, {cache: {ttl: 24 * 60 * 60 * 1000}});
```

When a stale entry carries an `ETag` (or `Last-Modified`), the next read sends a conditional request; a `304` merges the fresh headers into the entry (except `content-length`), refreshes the TTL, and reuses the stored body.

## Skip the cache for one request

`cache: false` bypasses the cache for a single call — handy for a forced refresh while caching stays on globally.

```js
const fresh = await io.get('https://api.example.com/config', null, {cache: false});
```

## Scope the default

`io.cache.theDefault` — a boolean or a predicate `(options) => boolean` — decides which GETs are cached when a request does not say. The shipped default is `options => !options.transport` (every GET on the default transport). A per-request `cache` option always wins; `cache: true` pulls a request back in when the default excludes it.

```js
// String(): io.run / io.adopt pass options through raw, so url may be a URL instance or absent
io.cache.theDefault = options => String(options.url).startsWith('https://api.example.com/');
io.cache.theDefault = false; // nothing is cached unless a request passes cache: true / {ttl: ms}
```

## Defeat intermediary caches

`bust: true` appends a uniquifying query parameter (`io-bust=<unique>`) so proxies and the browser's HTTP cache cannot serve a stale copy; `bust: 'name'` picks the parameter name. Busted requests are never stored in `io.cache`.

```js
const latest = await io.get('https://api.example.com/config', null, {bust: true});
// -> GET /config?io-bust=… — every intermediary sees a fresh URL
```

## Invalidate entries

`io.cache.remove(target)` accepts three shapes. A plain URL evicts that exact entry; a string ending in `*` evicts by prefix; a `RegExp` or a predicate is matched against the cache key, which has the form `GET <canonical-url>` (query sorted, fragment dropped).

```js
await io.cache.remove('https://api.example.com/users/42'); // exact URL
await io.cache.remove('https://api.example.com/users/*'); // prefix
await io.cache.remove(/\/users\//); // RegExp over the key
await io.cache.remove(key => key.includes('draft')); // predicate over the key
```

A prefix string is compared literally, so `/users/1*` matches `/users/12` as well as
`/users/1/posts`. That is the shape a REST hierarchy walks into: when a resource changes its
sub-resources are stale too, and those are what you want to drop, without taking its numeric
neighbours along. Two calls say it without a pattern:

```js
await io.cache.remove('https://api.example.com/users/1'); // the resource
await io.cache.remove('https://api.example.com/users/1/*'); // and everything under it
```

That covers the resource and its sub-resources, and an exact URL owns its `accept` variants, so
one call clears every representation of it. What it leaves behind is a **query variant of the
resource itself** — `/users/1?fields=name` is a different canonical URL, so neither call
matches it. Where a resource is read with `fields`, `sort`, `expand`, or paging, match the key
with a boundary group instead:

```js
await io.cache.remove(/^GET https:\/\/api\.example\.com\/users\/1(\/|\?|$)/);
```

The group is what keeps `/users/12` out: `/` for a sub-resource, `?` for a query on the resource,
`$` for the bare URL. A prefix string also has to be absolute unless a `location` exists to
resolve it against, so it is a browser-only shortcut; an absolute URL or a `RegExp` works
everywhere.

## Clear everything or sweep the expired

`clear()` drops the whole cache; `sweep()` removes only entries past their TTL, which is useful to run on a timer to reclaim memory.

```js
await io.cache.clear(); // wipe all entries
await io.cache.sweep(); // drop only expired entries

setInterval(() => io.cache.sweep(), 60 * 1000);
```

## Clear on a change of identity

The default store persists, so a response cached for one user outlives the page that fetched it.
Entries expire on their TTL, but nothing sweeps them on a schedule — `io.cache.sweep()` runs when
you call it or when a write hits the quota — so the bytes sit in the store until something
removes them. Two places to call `io.cache.clear()`:

**At page init**, in the same bootstrap that reads your session. A page load then becomes the
universal reset, and every identity change that goes through one is covered without tying a flush
to each event:

```html
<script type="module">
  import io from 'double-meh';

  await io.cache.clear();
</script>
```

**On an expiry you cannot renew**, in the flow that shows the modal and redirects, before the
redirect leaves.

The library has the primitive and no policy: nothing ties a flush to sign-in, sign-out, or a
change of account, so a single-page application that switches identity without a page load has to
call `clear()` itself. A `no-store` response is handled for you, though: it is cached for the page
in a volatile tier and never written to the configured backend, so a reload or a navigation is
enough to lose it. See [Server cache directives](services-cache#server-cache-directives).

## Choose a backend

In a browser the default resolves to IndexedDB, falling back through the Cache API and
`sessionStorage` to memory; outside a browser it is memory. For how that is chosen and reported,
see [the default ladder](storage#the-default-ladder). Override it when the cache should outlive
something else, or outlive less.

| The cache should…                        | Use                                                  |
| ---------------------------------------- | ---------------------------------------------------- |
| die with the tab                         | `webStorage()` — `sessionStorage`, as `heya-io` did  |
| outlive the tab, on the same origin      | `webStorage({store: localStorage})`                  |
| survive reloads, ordinary response sizes | `indexedDbStorage()`                                 |
| hold large bodies                        | `opfsStorage()`                                      |
| be shared with a service worker          | `cacheApiStorage()` — see [sw](sw)                   |
| survive CLI runs                         | `fsStorage()`, or `sqliteStorage()` for many entries |

```js
import io from 'double-meh';
import {indexedDbStorage} from 'double-meh/storage/indexed-db.js';

io.cache.storage = indexedDbStorage({name: 'my-app'});
```

Assign it before the first request you want cached; entries already written stay in the old store.
Full per-backend detail, including the quota and encoding trade-offs, is on
[Storage backends](storage).

To let the page decide, hand `autoStorage` a list in your order of preference and it keeps the
first that survives a real write:

```js
import {autoStorage} from 'double-meh/storage/auto.js';
import {indexedDbStorage} from 'double-meh/storage/indexed-db.js';
import {cacheApiStorage} from 'double-meh/storage/cache-api.js';
import {memoryStorage} from 'double-meh/storage/memory.js';

io.cache.storage = autoStorage([
  () => indexedDbStorage({name: 'my-app'}),
  () => cacheApiStorage({name: 'my-app'}),
  memoryStorage
]);
```

See [Storage backends § Picking one at runtime](storage) for why the probe writes rather than
feature-detects.

## Install one from a code-forward script

A [code-forward](Concepts%3A-code-forward) script runs before anything has loaded, so it cannot
import a backend itself. Queue the swap instead: the drain runs `setup` before it adopts anything,
and **waits for a setup callback that returns a promise**, so the prefetch handed over in the same
script lands in the store you chose rather than in the default one.

```html
<script>
  const dm = (window.__doubleMeh ||= {});

  (dm.setup ||= []).push(async io => {
    const {indexedDbStorage} = await import('/js/double-meh/storage/indexed-db.js');
    io.cache.storage = indexedDbStorage({name: 'my-app'});
  });

  (dm.arrived ||= []).push(['/api/me', fetch('/api/me')]);
</script>
```

Preload the backend so that `import()` costs no round trip:

```html
<link rel="modulepreload" href="/js/double-meh/storage/indexed-db.js" />
```

A setup callback that rejects — an import that 404s, a backend the browser refuses — does not wedge
anything: the drain proceeds and the prefetch still lands, in the default store. Without the
`setup` queue the swap would happen in your entry module, which runs after the drain, so the
prefetched entries would go to the default store and the chosen one would start empty.

## See also

- [Basics](Cookbook%3A-basics)
- [Deduping & prefetch](Cookbook%3A-deduping-and-prefetch)
- [Requests & responses](Cookbook%3A-requests-and-responses)
- [Retries](Cookbook%3A-retries)
