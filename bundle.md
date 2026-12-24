# Bundle transport

Batches eligible GETs, and `QUERY`s with their bodies, into **one** `PUT` to a bundler endpoint and transparently unbundles the combined response — each request keeps its own promise, cache entry, ETag/304 revalidation, and error. The win is **compression locality** (many small responses share one compression window; measured ~40–48% fewer bytes on bursts of small JSON) plus cross-origin aggregation no HTTP/2 connection can do. Off by default: bundling needs a server counterpart, which [double-meh-bundler](https://github.com/uhop/double-meh-bundler) provides (`npm i double-meh-bundler`).

```js
import io from 'double-meh';

io.bundle.url = '/bundle'; // the bundler endpoint (a separate server component)

// join the default window (~20ms): a burst rides one PUT
const [user, config] = await Promise.all([
  io.get('/api/me', null, {bundle: true}),
  io.get('/api/config', null, {bundle: true})
]);
```

Enable it wholesale with a predicate instead of per request: `io.bundle.theDefault = options => …` (the per-request `bundle:` option always wins).

## Named bundles — no window, no waiting

A string names a bundle that collects until _you_ flush it — the synchronous-burst case pays zero window delay:

```js
const parts = [
  io.get('/api/orders', null, {bundle: 'dash'}),
  io.get('/api/alerts', null, {bundle: 'dash'})
];
await io.bundle.flush('dash'); // sends now; resolves after the response is unpacked
```

A forgotten flush is not a hang: named bundles auto-flush after `io.bundle.maxWait` (default 500ms). Manual lists in one shot: `io.bundle.submit(['/api/a', '/api/b'])` returns the array of promises.

## Configuration

| Knob                | Default | Meaning                                                                                                                                                                           |
| ------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`               | `''`    | The default bundler endpoint; bundling is inert until set.                                                                                                                        |
| `method`            | `'PUT'` | The envelope's verb. See [Why the envelope is a PUT](#why-the-envelope-is-a-put).                                                                                                 |
| `waitTime`          | `20`    | Auto-flush window of the default bundle, ms.                                                                                                                                      |
| `maxSize`           | `20`    | A window reaching this flushes immediately; larger flushes chunk.                                                                                                                 |
| `minSize`           | `2`     | Below this a flush sends its requests individually — a degenerate bundle is not worth the round-trip.                                                                             |
| `maxWait`           | `500`   | Safety auto-flush for named bundles, ms.                                                                                                                                          |
| `writeThrough`      | `false` | Also write parts into the Cache API (a cache name, or `true` for `"io-shared"` — the [SW integration](sw) shared tier) so a service worker can serve them to unadorned `fetch()`. |
| `retryIndividually` | `false` | On a rejected envelope, send each request on its own instead of failing every caller. See [When a bundle is rejected](#when-a-bundle-is-rejected).                                |
| `streaming`         | `false` | Ask the bundler for the streamed `+jsonl` framing and resolve each waiter as its part arrives. See [Streaming](#streaming).                                                       |

Multiple bundlers select by host or by URL; the first match wins, and `io.bundle.url` is the
catch-all.

```js
io.bundle.register({url: 'https://bundler.example.com/b', host: 'api.example.com'});
io.bundle.register({url: '/local-bundle', host: ['a.example.com', 'b.example.com']});
io.bundle.register({url: '/api-bundle', match: '/api/'}); // by URL prefix
```

**Prefer `host` for choosing between APIs.** It is compared against the parsed, lower-cased
`URL.host`, so the port counts and there is no boundary to get wrong; a string, an array, a
RegExp, or a predicate over the host all work, and a URL that will not parse matches nothing.
`match` is for narrowing _within_ a host: a string `match` is a literal prefix, so
`'https://api.example.com'` also matches `https://api.example.com.evil.test/steal`. Give both and
both must pass.

That prefix hazard costs availability before it costs anything else. A bundler rejects URLs it is
not meant to handle, and it may reject the **whole bundle** for one of them — so a single
stray URL swept in by a loose prefix fails every request in that window, not just itself. Selecting
by host keeps foreign URLs out of the envelope in the first place.

Client-side selection is routing, not enforcement. A bundler is reachable by anyone who can post
to it, and nobody wants a free-for-all proxy, so the bundler checks each host and URL in the
envelope against an allow list of its own and rejects what is not on it — usually behind auth as
well. Selecting by host on the client keeps foreign URLs out of the envelope; it is not what makes
the bundler safe.

Two deployment notes follow. Leave `io.bundle.url` empty when you use per-host bundlers, or it
becomes a catch-all that ships every bundled request, to any host, to one endpoint. And an
unrouted host passes through on its own when bundling is on by default (`io.bundle.theDefault`);
an explicit `bundle: true` with no matching bundler is a `TypeError` instead, which is the loud
form.

## When a bundle is rejected

Every caller in the window fails. The envelope is one request, so its rejection is theirs, and
`io.cache` never saw the responses that were never fetched.

`retryIndividually` changes that: each request in the window continues down its own chain, as
though it had never been bundled, and the page gets its data at the cost of the round trips
bundling was saving.

```js
io.bundle.retryIndividually = true;
io.bundle.register({url: '/b', host: 'api.example.com', retryIndividually: true}); // or per bundler
```

It is off by default on purpose. A rejected envelope means a misconfiguration on one side or the
other — the bundler does not serve one of those hosts, or the endpoint is wrong — and a
silent recovery hides it, while asking a bundler that meant to refuse to answer the same requests
one at a time. Turn it on where availability during a misconfiguration matters more than
finding out about it quickly.

The fallback covers a **rejected** envelope. A failure part-way through reading a streamed bundle
is a torn or malformed response rather than a refusal, so it still fails the callers that had not
yet received a part; retrying there would hide a protocol fault. Parts that already landed are
settled either way.

## Why the envelope is a PUT

A bundle request is a read of many resources, so `QUERY` (RFC 10008) describes it better than
`PUT` does, and a `QUERY` envelope would be cacheable in principle — which is the whole appeal.
The default stays `PUT` because the envelope is the one part of bundling an intermediary sees, and
shared caches key on method and URI without partitioning on a body. Until an edge understands
`QUERY`, a `QUERY` envelope gains nothing, and a proxy that allowlists methods may reject it.

So it is an option rather than a constant. A deployment whose edge handles `QUERY` flips one
setting:

```js
io.bundle.method = 'QUERY'; // the default bundler
io.bundle.register({url: '/api-bundle', match: '/api/', method: 'QUERY'}); // or just this one
```

It is per bundler as well as global, because what an endpoint and the hops in front of it accept
is a property of that deployment. A registered bundler falls back to `io.bundle.method` when it
says nothing.

Note what this does **not** change: parts are fields in a JSON document, never requests on the
wire, so no intermediary ever sees a part's verb. Bundling is therefore a way to get
`QUERY`-shaped reads answered today without any proxy or cache having to understand `QUERY` —
the query never leaves the payload.

## QUERY parts

A `QUERY` joins a bundle as a part with its body, and the bundler sends it upstream as a `QUERY`:

```js
const [results, me] = await Promise.all([
  io.query('/api/products/search', {category: 'audio', limit: 20}, {bundle: true}),
  io.get('/api/me', null, {bundle: true})
]);
```

The body rides the way a response part's does. JSON rides inline when it reserializes to the same
text, so the bundler sends the bytes this request would have sent; other JSON, and a JSON string,
ride as their text. Text rides as a string, and bytes as base64 with `"encoding": "base64"`. A
`Blob`, stream, or `FormData` body can't be read when the parts are built, so that request goes on
its own.

A bundler serves `QUERY` parts only when its deployer opts in (double-meh-bundler's
`methods: ['GET', 'QUERY']`). One that doesn't answers the part with a synthetic 405. The client
then sends that request on its own and, for the instance's lifetime, sends later `QUERY`s to that
bundler's URL directly instead of offering them. An upstream's own 405 is a real answer and reaches
the caller as `BadStatus`.

A plain `io.bundle.theDefault = true` still covers GETs only, so a `QUERY` joins when its own
`bundle` option says so, or when a `theDefault` function returns true for it. A part's answer is
keyed by its URL, which identifies a GET, so the client keeps a `QUERY` part's answer out of the
shared tier (`writeThrough`). An answer that arrives after its caller aborted is dropped, and no
later request is served from it.

## What is (and isn't) bundled

GET, and `QUERY` as described in [QUERY parts](#query-parts); streaming (`io.stream`, records, SSE) and `bust` requests never bundle; a custom `transport` opts out. Identical in-flight GETs collapse into a single part (track-key dedup), and cache hits never enter a window at all — only true misses ride the bundle. Per-request `bundle: false` exempts a request (the bundle's own PUT uses it internally).

Everything composes: auth inspectors enrich the bundle PUT like any request, `io.inFlight` and the events count each bundled request and the bundle PUT beside them (the [activity](services-activity) service counts that PUT as a read), a failed PUT rejects every waiter with a `FailedIO` (cause attached), a bundler-side per-part failure (`synthetic: true`) becomes that caller's `FailedIO` (except a synthetic 405 on a `QUERY` part, which sends the request on its own), and a genuine upstream 4xx/5xx part throws the usual `BadStatus` with the parsed body.

## Streaming

By default a bundle resolves all at once: the response arrives, the envelope is unpacked, every waiter settles. With `io.bundle.streaming = true` the send instead offers `application/vnd.double-meh.bundle+jsonl`, and a bundler that speaks it flushes parts as their upstreams complete — **each waiter resolves the moment its own part lands**, so one slow upstream stops holding the whole window hostage.

```js
io.bundle.streaming = true; // or per bundler: io.bundle.register({url, match, streaming: true})
```

Nothing else changes. Parts, ids, caching, `writeThrough`, synthetic-part errors and `BadStatus` mapping all behave identically — only the arrival timing differs. The `Accept` offers both types, so a bundler that answers the buffered `+json` anyway is handled transparently and you lose nothing but the early delivery.

Two things worth knowing before turning it on:

- **It costs compression.** Parts only arrive early if the server flushes its compressor per part, which measures +25% bytes at 10 parts and +57% at 50 versus one-shot gzip. Compression locality is the reason bundling beats HTTP/2 in the first place, so this is a real trade — stream when part latencies are uneven enough that time-to-first-part matters more than bytes. That is why the default is `false`.
- **Parts arrive in completion order**, not request order. Correlation has always been by `id`, so nothing breaks; just do not infer order from the wire.

## Bundles from any endpoint

The unbundler keys on the response MIME type (`application/vnd.double-meh.bundle+json`), not on the endpoint — **any** response shaped as a bundle is unpacked: parts with waiters resolve them; unclaimed parts are treated as prefetches and adopt-seeded into the cache for future requests. Pair with `io.bundle.fly(['/api/x'])` to hold a promise for a part you expect some endpoint to push.

That makes a purpose-built route a **custom bundler**: an endpoint can run a cascade server-side (fetch A, derive B from it, collect whatever else the page needs) and return all of it as one bundle, in whatever order it likes. A part needs a `url` to be adoptable; `id` matters only for correlating a caller that is already waiting, so a cascade endpoint can omit ids entirely. Pairs well with [code-forward](Concepts%3A-code-forward), where a page's whole cold start becomes one request.

This inspector handles the buffered form only, and matches the content type by **essence** rather than prefix — `…bundle+json` is a string prefix of `…bundle+jsonl`, so a `startsWith` test would unpack a streamed body as if it were a document. Streamed bundles are read by the send itself, not by the inspector, so a `+jsonl` payload pushed from an unrelated endpoint is not adopted.

## The wire format (v1)

Request `application/vnd.double-meh.bundle-request+json`, response `application/vnd.double-meh.bundle+json` (or `…+jsonl` when streamed — a `{"v":1}` header line then one part per line, same part shape, so `v` stays 1 and the content type is the discriminator); envelopes `{v: 1, parts: [...]}` correlated by client-assigned `id`, parts echoing their `url`. Conditional headers ride per part (so 304 revalidation works through the bundler), and a `QUERY` part carries its `body` and `content-type`; auth and cookies stay on the outer request for the bundler to propagate. The exhaustive spec, with the server-side obligations (`isUrlAcceptable` allow-list, header handling, synthetic failures), lives in the design record. [double-meh-bundler](https://github.com/uhop/double-meh-bundler) is the server implementation — a web-standard fetch handler with Node and Koa adapters, buffered or streamed — and the `bundle` route of the test-server fixtures plugin is the minimal in-repo reference.

## See also

- [Caching cookbook](Cookbook%3A-caching)
- [Code-forward](Concepts%3A-code-forward)
- [Requests & options](Requests-and-options)
- [double-meh-bundler](https://github.com/uhop/double-meh-bundler) — the server side of the protocol
- [Compression encoders](encoders)
