# Cookbook: Adapting Endpoints

Components that fetch their own data — a table, a form, a chart — are only reusable if they can
assume **one** response shape. Real endpoints rarely agree on one. Rather than teaching every
component about every vendor, adapt at the I/O layer: a pair of URL-scoped hooks turns a vendor's
shape into your house shape, once, for every consumer that touches that endpoint.

The house shape used throughout this wiki is the one
[`io.paginate`](helpers) understands natively — `data`, `offset`, `limit`, an optional `total`, and a
`links` object with `prev`/`next`.

## Normalize a response envelope

A response inspector receives the finished [envelope](envelope) and may rewrite it in place. This is
the whole adapter for a Django REST Framework collection (`{count, next, previous, results}`):

```js
import io from 'double-meh';

io.inspect.response(envelope => {
  const body = envelope.data;
  if (!body || !Array.isArray(body.results)) return; // not a collection — leave it alone
  envelope.data = {
    data: body.results,
    total: body.count,
    links: {next: body.next, prev: body.previous}
  };
}, 'https://api.example.com/');
```

Every consumer of that host now sees the house envelope — including `io.paginate`, which will follow
`links.next` without knowing DRF exists:

```js
for await (const row of io.paginate('https://api.example.com/products')) render(row);
```

Guard the shape before rewriting, as above. An inspector scoped to a host still sees _every_ response
from it, collections and single objects alike, so a bare `envelope.data = {...}` would mangle the
ones you did not mean.

## Reshape the request

A request inspector runs on the prepared request and can rewrite the URL — useful when a vendor spells
the paging parameters differently:

```js
io.inspect.request(request => {
  const url = new URL(request.url); // absolute: the match below is an absolute prefix
  const q = url.searchParams;
  for (const [ours, theirs] of [
    ['offset', 'skip'],
    ['limit', 'take']
  ]) {
    if (!q.has(ours)) continue;
    q.set(theirs, q.get(ours));
    q.delete(ours);
  }
  request.url = url.href;
}, 'https://vendor.example.com/');
```

For anything that is a plain _default_ rather than a transformation, prefer `io.defaults` — it is the
lowest merge layer, so per-call options still win:

```js
io.defaults('https://vendor.example.com/', {
  accept: 'application/vnd.vendor+json',
  listSeparator: ',' // this vendor wants ?tags=a,b rather than repeated keys
});
```

## Scope it

Every hook takes an optional match — a URL prefix, a `RegExp`, or a predicate:

```js
io.inspect.response(normalizeDrf, 'https://api.example.com/'); // prefix
io.inspect.response(normalizeOData, /\/odata\//); // RegExp
io.inspect.response(normalizeLegacy, url => url.includes('/v1/')); // predicate
```

Unscoped hooks run for every request, so give an adapter the narrowest match that covers its endpoint.
When two APIs need genuinely different _machinery_ rather than different settings — separate caches,
separate services — reach for `io.create()` instead; see
[Cookbook: multiple APIs](Cookbook%3A-multiple-apis).

## Take over a whole content type

When a vendor ships its own media type rather than a differently-shaped JSON, the seam is
`registerMime` (decode) and `registerData` (encode) rather than an inspector — the decode runs on
error bodies too, so `BadStatus.problem` picks the vendor's fault envelope up for free. Response
inspectors are for reworking _shared_ MIME types that must not be hijacked globally. See
[Concepts: pluggable envelopes](Concepts%3A-pluggable-envelopes).

## Where each hook runs, and what it affects

The two sides are not symmetric, and the difference shows up in the cache:

| Hook                  | Runs                                            | Affects the cache key? | Cache stores      |
| --------------------- | ----------------------------------------------- | ---------------------- | ----------------- |
| `io.defaults`         | lowest merge layer, before the request is built | **yes**                | —                 |
| `io.inspect.request`  | after `prepare`, before request identity        | **yes**                | —                 |
| `io.inspect.response` | after the service onion, on the way out         | no                     | the **wire** body |

So a request-side rewrite canonicalizes identity too — two vendor spellings of one resource collapse
onto a single cache and dedup entry.

A response-side rewrite does not, and that is deliberate: **the cache is a wire cache.** It holds what
the server actually sent, which is what keeps `ETag`/304 revalidation and `Vary` selection meaningful —
a reshaped entry would no longer correspond to any HTTP representation the server could revalidate.
It also keeps your adapter swappable: edit a transform and every cached entry stays valid, whereas a
cache of transformed bodies would keep serving the old shape until eviction. Transforms sit outside
the cache, and re-running one on each delivery costs a field reshuffle — nothing next to the request
it saved. Only worry about it if a response inspector does something genuinely expensive.

## Adapt a job API

[`io.job`](helpers#iojoburl-data-options) submits a job with `POST`, and its default adapter reads
`status` and `results_url`. Some servers take the submit as a `PUT`, name the payload's fields
differently, or report a job's state their own way. The same two hooks adapt them, because the
submit, every status poll, and the results read all go through the pipeline.

Rewrite the submit with a request inspector whose match names exactly the submit endpoint:

```js
io.inspect.request(request => {
  const {requests} = JSON.parse(String(request.body));
  return {...request, method: 'PUT', body: JSON.stringify({tasks: requests})};
}, /^https:\/\/vendor\.example\.com\/tasks(\?|$)/);
```

A string match is a prefix, so `'https://vendor.example.com/tasks'` would also catch the status URL
`/tasks/t1` and the results under it, and turn every poll into a `PUT`. Anchor a `RegExp` at the end
of the path, as above, or compare the path in a predicate:
`url => new URL(url).pathname === '/tasks'`.

Then map the server's status and results, in place, into the shape the default adapter reads:

```js
io.inspect.response(envelope => {
  const body = envelope.data;
  if (body?.state) {
    const status = {RUNNING: 'running', FINISHED: 'done', FAILED: 'failed'}[body.state];
    envelope.data = {status: status ?? body.state, results_url: body.output_href};
  } else if (Array.isArray(body?.items)) {
    envelope.data = {answers: body.items};
  }
}, 'https://vendor.example.com/');

const results = await io.job(
  'https://vendor.example.com/tasks',
  {requests},
  {retry: true, idempotencyKey: true}
);
```

Retrying is opt-in for every request, so the call passes `retry`. It also passes `idempotencyKey`,
because the retry service retries a `POST` only when it carries a key, and the submit is a `POST`
as far as the service knows. With either option missing, a failed submit rejects the call.

To keep the mapping local to the job calls, replace the adapter's `state` and `result` functions
through `options.job` instead. For more information, see [helpers](helpers#another-servers-shape).

Two limits apply:

- **A status URL that is the submit URL.** Some APIs poll the same URL that took the submit. There a
  URL can't tell the submit from a poll, so the request inspector also checks
  `request.method === 'POST'` and leaves any other request as it is.
- **The retry service still sees a `POST`.** An inspector changes the request after the services
  have read the options. So a `PUT` submit, safe to repeat on its own, still needs the
  `idempotencyKey` a `POST` does before it is retried, and the key also sends an `Idempotency-Key`
  header.

The other route is to submit with `io.full.put` and pass the response's `location` to
`io.job.wait`. The retry service then sees the `PUT`, but `wait` hasn't seen the submit's answer: it
polls at once, ignores the submit's `Retry-After` and `poll` block, and counts its deadline from
the call.

## See also

- [Cookbook: multiple APIs](Cookbook%3A-multiple-apis) — scoped configuration and isolated instances
- [Concepts: pluggable envelopes](Concepts%3A-pluggable-envelopes) — the encode/decode seams
- [helpers](helpers) — `io.paginate` and the envelope it walks, and `io.job`
- [Requests & options](Requests-and-options) — the option surface an adapter shapes
