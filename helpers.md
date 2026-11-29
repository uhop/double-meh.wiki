# Helpers

Higher-level glue built on the core verbs: `io.update` turns a read-modify-write into a safe conditional `PUT` with automatic conflict retry, `io.paginate` iterates a paged collection row by row, `io.getByIds` batch-reads a set of ids in one request, and `io.job` follows a long-running server job to its results.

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

// submit a job, wait for it at the server's pace, and get its results
const report = await io.job('/jobs', {requests}, {idempotencyKey: true});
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

## io.job(url, data?, options?)

A client for the async request-reply pattern. A server that takes a long job answers `202 Accepted` and names a status monitor. `io.job` polls the monitor at the pace the server asks for, and resolves with the job's results:

```js
const results = await io.job('/jobs', {requests}, {idempotencyKey: true});
```

The steps:

1. `POST`s `data` to `url`. A success other than `202` means the server finished at once, and its data is the answer.
2. Finds the monitor: the `Location` header, else the body's `status_url`. Relative URLs resolve against the response. A `202` that names neither throws `FailedIO`.
3. Waits, then `GET`s the monitor with `cache: false`, since a cached "running" never changes. Polls take `retry: true` unless you pass `retry`, because a poll is safe to repeat.
4. Reads each answer. A job that is done resolves, and a failed or cancelled one throws.
5. Reads the result of a job that is done: the body's `results_url`, read with `cache: false` because a read made while the job ran may have cached a partial result there, else the result the monitor redirected to, else a `result` field, else the body itself.

The submit is retried only when you pass both `retry` and `idempotencyKey`: the [retry service](services-retry) retries a `POST` only when it carries a key, so a retry can't queue a second job. Polls and the results read carry your `headers`, `signal`, `timeout`, `transport`, `fetch`, `retry`, `mock`, `track`, `bundle`, and `meta`. Options that shape the submit (`query`, `ifMatch`, `idempotencyKey`, `as`, and the others) stay on the submit.

### How a job ends

The monitor's answer decides:

- **Done** — the answer was redirected (the monitor answered `303 See Other`, and `fetch` followed it), or the body's `status` (or `job.status`) is `done`, `succeeded`, or `completed`.
- **Failed** — the status is `failed`. The call throws an `IOError` whose `envelope` is the last status.
- **Cancelled** — the status is `cancelled` or `canceled`, and the call throws in the same way. A server that keeps a cancelled job's partial results readable still serves them at its results URL.
- **Pending** — any other status value, so a server can add intermediate states. A body without a status field is pending on a `202`, and done otherwise.

Status values match in any case.

### Pacing

A `Retry-After` on the last answer sets the next wait. Without one, the schedule does: it starts at `initial`, multiplies by `factor` per wait up to `max`, and moves each wait by a random amount up to `jitter`, either way. A `poll` block in the submit's body (`{initial_ms, factor, max_ms, jitter_ms}`) sets the schedule for that job. Otherwise `io.job.schedule` does, which defaults to `{initial: 500, factor: 1.5, max: 30000, jitter: 250}`. No wait is longer than `max`, `Retry-After` included.

### The deadline, and aborting

`deadline` caps the whole job in ms, counted from the submit. At the deadline the request in flight, or the wait, is aborted, and the call throws `TimedOut`. It defaults to `io.job.deadline`, which is `Infinity`. A value past the timer range (2^31 - 1 ms) is no limit either. A deadline that isn't a positive number throws `RangeError` before anything is sent.

```js
const results = await io.job('/jobs', {requests}, {deadline: 10 * 60 * 1000});
```

Your `signal` stops the polling the same way, and the call throws its abort reason. Neither one cancels the job on the server, which keeps running.

### Progress, and a job submitted earlier

`onStatus(env)` is called with each status envelope, the last one included:

```js
await io.job('/jobs', {requests}, {onStatus: env => showProgress(env.data.job.done)});
```

`io.job.wait(monitor, options?)` follows a job submitted earlier, by its monitor URL. Its first poll goes out at once, and its deadline counts from the call.

### Another server's shape

`io.job.adapter` holds the four functions that read the wire, and the defaults speak the shapes listed in the earlier sections:

- `monitor(env)` returns the monitor URL from the `202`.
- `pacing(env, attempt, submitted)` returns the ms to wait before the next poll.
- `state(env)` returns `'pending'`, `'done'`, `'failed'`, or `'cancelled'`.
- `result(env)` returns `{url}` to read or `{data}` to resolve with.

Replace a function for one call through `options.job`, or for the instance on `io.job.adapter`:

```js
const output = await io.job('/builds', spec, {
  job: {
    monitor: env => env.data.watch,
    state: env => (env.data.phase === 'ready' ? 'done' : 'pending'),
    result: env => ({data: env.data.output})
  }
});
```

The adapter only reads answers, so the submit is always a `POST` of `data`. To send it as a `PUT`, or in another payload shape, rewrite it with a request inspector. For more information, see [Cookbook: adapting endpoints](Cookbook%3A-adapting-endpoints#adapt-a-job-api).

## See also

- [Core API](Core-API)
- [Envelope](envelope)
- [Cache](services-cache)
- [Retry](services-retry) — polling that re-sends the same request
- [Events](events)
