# Helpers

Higher-level glue built on the core verbs: `io.update` turns a read-modify-write into a safe conditional `PUT` with automatic conflict retry, `io.paginate` iterates a paged collection row by row, and `io.getByIds` batch-reads a set of ids in one request.

```js
import io from 'double-meh';

// bump a counter without clobbering a concurrent writer
const updated = await io.update('https://example.com/u/1', cur => ({
  ...cur,
  n: cur.n + 1
}));

// walk a paged collection as if it were one list
for await (const product of io.paginate('/products', {category: 'audio'})) {
  render(product);
}

// one request for a hand-picked set of ids
const selection = await io.getByIds('/products/by-ids', ['ap-31', 'ap-77']);
```

## io.update(target, fn, options?)

An optimistic-concurrency read-modify-write. `update`:

1. `GET`s the current representation with its envelope (cache bypassed), capturing the `ETag`.
2. Calls `fn(data)` to produce the next value (`fn` may be async).
3. If `fn` returns `undefined`, nothing is written — the current data is returned as-is.
4. Otherwise `PUT`s the result with `If-Match: <etag>`, so the server rejects the write if the resource changed underneath you.
5. On success, invalidates the target's cache entry — keyed by the full built URL, query included — when the cache is active, and returns the `PUT` result.

If the `PUT` comes back `412 Precondition Failed`, `update` re-reads the resource, re-applies `fn` to the fresh data, and retries — up to 3 conflict retries before the `BadStatus` error is rethrown. Any non-412 error propagates immediately.

The `ETag` is what makes the write safe, so when the initial `GET` returns none, `update` throws an `IOError` rather than risk a blind overwrite. Pass `{force: true}` to update unconditionally — with no `ETag` the `PUT` then goes out without `If-Match`.

```js
await io.update('/api/no-etag/1', doc => ({...doc, seen: true}), {force: true});
```

```js
// read-modify-write: append a tag, retrying if someone else writes first
const result = await io.update('/api/doc/42', doc => ({
  ...doc,
  tags: [...doc.tags, 'urgent']
}));
```

Return `undefined` from `fn` to abort the write conditionally — a convenient no-op when the current state already satisfies you:

```js
await io.update('/api/doc/42', doc => (doc.archived ? undefined : {...doc, archived: true}));
```

`options` (third argument) is forwarded to both the `GET` and the `PUT`, so you can pass headers, query, `signal`, and other per-request settings. Note that `cache: false` (on the read) and `ifMatch` (on the write) are set for you.

`target` may be a URL string, a `URL`, or an options object with a `url` — the same shapes the core verbs accept.

## io.paginate(url, data?, options?)

An async iterable of **rows** across a paged collection — the request fires on the first iteration, pages load as you consume, and the loop ends at the collection's end. It understands the common paging shapes and picks per response:

1. **Body links** — an envelope with a `links` object follows `links.next` (relative URLs resolve against the response); a missing/`null` `next` is the last-page signal.
2. **Cursor** — an envelope with a `cursor` echoes it back (`?cursor=…`) until the server returns a `null`/absent cursor.
3. **Offset** — an envelope echoing a numeric `offset` advances by `items.length` (never by the requested limit — servers clamp), reuses the echoed effective `limit`, and stops at `offset + items.length >= total`, on a page shorter than `limit`, or on an empty page.
4. **Bare arrays** — pages by the `Link` response header (`rel="next"`), GitHub-style.

They are tried **in that order, per response**: an envelope carrying more than one signal — a `links` object _and_ a `cursor`, say — is paged by the first shape that matches, so body links outrank a cursor, which outranks an offset. A body carrying none of the three is not the end of the walk — it falls through to the `Link` response header, and only an absent `rel="next"` there stops the iteration.

The page array is `data` in an envelope (`{data, offset, limit, total?, links?}`) or the body itself; anything else throws `FailedIO`. A continuation that repeats a page — a self-referential `next`, a stuck cursor, or an `offset` that fails to advance — also throws `FailedIO` instead of looping forever. The offset check matters most against a server that silently ignores an `offset` parameter it does not recognize: every page then looks like the first, and only the non-advancing check ends the walk.

```js
// start at a specific page and size — the page option lowers to ?offset=&limit=
for await (const row of io.paginate('/products', null, {page: {offset: 40, limit: 20}})) {
  render(row);
}

// stop early: breaking out is fine — nothing else is fetched
for await (const row of io.paginate('/logs', {level: 'error'})) {
  if (isOld(row)) break;
}
```

`data` and `options` behave exactly like `io.get`'s — query dicts, headers, `signal`, `cache`, and the `page: {offset, limit, cursor}` option (which also works on plain verbs).

## io.getByIds(url, ids, options?)

A batch read for a set of identifiers: one request instead of N. The natural form is a plain, **cacheable** `GET` with the list comma-joined into one `ids` parameter; when the built URL would exceed `io.getByIds.urlLimit` (default 2000 characters), the list moves into a body instead.

```js
const result = await io.getByIds('/users/by-ids', ['yr8', '6Rc', '3kTMd']);
// GET /users/by-ids?ids=yr8,6Rc,3kTMd
// → {data: [{...}, {...}, null]}  — length-preserving, misses come back as null

// thousands of ids? the list moves to a body automatically
await io.getByIds('/users/by-ids', manyIds);
// POST /users/by-ids  {keys: [...]}
```

### The overflow body: POST or QUERY

`io.getByIds.overflow` decides which verb carries it, and the default is `'post'`.

A `POST` is what the pattern has always used, and it costs the cacheability the `GET` form had:
nothing shares or stores an unsafe method, so a batch read that overflows is refetched every
time. [`QUERY`](key#the-body-dimension) carries the same `{keys: [...]}` body and says the truth
about it — a safe, idempotent read — so it is tracked and cached like the `GET`, keyed by
its body, and two different id lists are two entries rather than one collision.

```js
io.getByIds.overflow = 'query'; // where the server speaks it
```

It is opt-in because the server has to accept the method; there is no automatic substitution
either way, and a server that does not know `QUERY` answers `405`. For what that costs at the
edge, see [the bundler's envelope](bundle#why-the-envelope-is-a-put) — the same caching gap
applies to any intermediary between you and the API.

Other request options compose — `fields`/`expand` lowering and `query` params stay on the URL in both forms. The response passes through as-is (conventionally the length-preserving `{data: [...]}` envelope, in the caller's order).

## See also

- [Core API](Core-API)
- [Envelope](envelope)
- [Cache](services-cache)
- [Events](events)
